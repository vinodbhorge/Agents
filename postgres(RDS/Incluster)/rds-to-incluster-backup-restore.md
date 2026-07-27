# Runbook: Back up RDS PostgreSQL and restore it into the in-cluster PostgreSQL

A step-by-step, copy-pasteable guide to take a **full backup** of the managed
(AWS RDS) PostgreSQL and **restore** it into the in-cluster PostgreSQL
(`common-services-postgresql`). This is exactly the procedure used for the
`test-dev` and `purple-dots-dev` migrations, generalized so you can run it
yourself for any environment.

It covers the three application databases: **`aggregator`**, **`keycloak`**,
**`dpg`** (signals).

---

## 0. Read this first — key facts & gotchas

These are the non-obvious things that make the procedure work. Skipping them is
how restores go wrong.

1. **Run `pg_dump`/`pg_restore` from a pod, not your laptop.** `pg_dump` refuses
   to dump from a server newer than itself. RDS here is **PostgreSQL 17**; a
   laptop with `pg_dump` 16 fails. A throwaway `postgres:17-alpine` pod (or the
   in-cluster postgres pod itself) always matches the server version.

2. **The private RDS is reachable from inside the cluster.** RDS is
   `PubliclyAccessible=false`; its security group allows `5432` from the EKS
   node security group. So a pod in the cluster can reach the RDS endpoint
   directly — no VPN/port-forward needed for the dump. (A `rds-relay` service in
   the `default` namespace also exists if you prefer a `kubectl port-forward`.)

3. **Roles & passwords already match.** The in-cluster Postgres is seeded from
   the **same** `data-postgres` secret that seeded RDS, so the roles
   (`aggregator`, `dpg`) and their passwords are identical on both sides. That's
   why this is a **data** migration — you do **not** dump/restore roles/globals.

4. **The target databases must already exist with their extensions.**
   `deploy_common_services` brings up the in-cluster Postgres whose `initdb`
   creates the `aggregator`/`keycloak`/`dpg` databases, the `aggregator`/`dpg`
   roles, and the extensions (`pgcrypto`, `postgis`, `vector`, `cube`,
   `earthdistance`). Restore loads **data into these pre-created databases**.

5. **PostGIS `spatial_ref_sys` gotcha (dpg only).** `CREATE EXTENSION postgis`
   pre-populates the `spatial_ref_sys` table (~8500 rows), but `pg_dump` also
   dumps that table's data. Reloading it collides (duplicate keys) and it's
   owned by the RDS-only `rdsadmin` role. **Fix:** restore `dpg` with a TOC
   filter that skips the `spatial_ref_sys` data (Part B, step 3).

6. **HNSW index needs a portable pgvector build.** On x86 nodes without AVX-512
   (e.g. AMD `m6a`), the stock Bitnami pgvector crashes building the
   `item_search_embedding_hnsw` index (SIGILL). The in-cluster Postgres must run
   the portable image (`vinodbbhorge/postgresql:17.6.0-pgvector-portable`) for
   the restore to complete. If your target already runs that image (it does
   post-migration), there is nothing to do here.

7. **For a clean cutover, freeze writes.** If you are migrating live (not just
   taking a backup), scale the apps to 0 **before** the authoritative dump so no
   writes are lost between dump and cutover (see Appendix A).

---

## 1. Prerequisites

- `kubectl` pointed at the target cluster:
  ```bash
  kubectl config current-context     # confirm it's the right cluster
  ```
- The `data-postgres` secret exists in `common-services` (holds the passwords):
  ```bash
  kubectl -n common-services get secret data-postgres
  ```
- The in-cluster Postgres is up (for restore):
  ```bash
  kubectl -n common-services get sts common-services-postgresql
  ```
- Somewhere on your machine to keep the dump files.

---

## 2. Set variables

```bash
# --- edit these for your environment ---
export CS_NS=common-services
export RDS_HOST=purple-dots-dev-postgres.cbo8sc80w9ld.ap-south-1.rds.amazonaws.com
export DBS="aggregator keycloak dpg"
export WORKDIR=$HOME/pg-migration              # local dir for dumps
# ----------------------------------------

mkdir -p "$WORKDIR"

# Admin (superuser) password, read straight from the secret (never printed):
kubectl -n "$CS_NS" get secret data-postgres \
  -o jsonpath='{.data.postgres-password}' | base64 -d > "$WORKDIR/.pgpw"
export PGPW=$(cat "$WORKDIR/.pgpw")
```

---

## 3. Create a version-matched client pod

```bash
kubectl -n "$CS_NS" run pgclient --image=postgres:17-alpine \
  --restart=Never --command -- sleep 36000
kubectl -n "$CS_NS" wait --for=condition=Ready pod/pgclient --timeout=120s

# sanity: the pod can reach RDS and see the databases
kubectl -n "$CS_NS" exec pgclient -- env PGPASSWORD="$PGPW" \
  psql -h "$RDS_HOST" -U postgres -tAc \
  "SELECT datname FROM pg_database WHERE datistemplate=false ORDER BY 1;"
```

---

## Part A — Backup (pg_dump from RDS)

### A1. Dump each database (custom format)

```bash
for db in $DBS; do
  echo "dumping $db ..."
  kubectl -n "$CS_NS" exec pgclient -- env PGPASSWORD="$PGPW" \
    pg_dump -h "$RDS_HOST" -U postgres -Fc -d "$db" > "$WORKDIR/rds-$db.pgdump"
  echo "  $db -> $(wc -c < "$WORKDIR/rds-$db.pgdump") bytes"
done
```

`-Fc` = custom (compressed, selective-restore) format. These `.pgdump` files are
your full backup — keep them safe.

### A2. Record baseline row counts (for validation later)

```bash
rowcounts() {   # $1 = host, $2 = db  -> prints "schema.table|count" sorted
  local gen="SELECT string_agg(format('SELECT %L AS t, count(*) AS c FROM %I.%I', n.nspname||'.'||c.relname, n.nspname, c.relname), ' UNION ALL ') FROM pg_class c JOIN pg_namespace n ON n.oid=c.relnamespace WHERE c.relkind='r' AND n.nspname NOT IN ('pg_catalog','information_schema');"
  local q; q=$(kubectl -n "$CS_NS" exec pgclient -- env PGPASSWORD="$PGPW" \
        psql -h "$1" -U postgres -d "$2" -tAc "$gen")
  kubectl -n "$CS_NS" exec pgclient -- env PGPASSWORD="$PGPW" \
        psql -h "$1" -U postgres -d "$2" -tAF'|' -c "SELECT t,c FROM ($q) s ORDER BY t;"
}

for db in $DBS; do
  rowcounts "$RDS_HOST" "$db" > "$WORKDIR/rds-$db-rowcounts.txt"
  echo "$db: $(wc -l < "$WORKDIR/rds-$db-rowcounts.txt") tables"
done
```

> To restore into a **different** system later, these dump files are all you
> need — jump to Part B and point it at whatever target Postgres you like.

---

## Part B — Restore (pg_restore into the in-cluster Postgres)

The target is the in-cluster Postgres pod `common-services-postgresql-0`, which
already has the roles, databases and extensions (from its `initdb`).

### B1. Copy the dumps into the target pod

```bash
POD=common-services-postgresql-0
for db in $DBS; do
  kubectl cp "$WORKDIR/rds-$db.pgdump" "$CS_NS/$POD:/tmp/rds-$db.pgdump"
done
```

### B2. Restore `aggregator` and `keycloak` (full)

```bash
for db in aggregator keycloak; do
  echo "restoring $db ..."
  kubectl -n "$CS_NS" exec "$POD" -- env PGPASSWORD="$PGPW" \
    pg_restore -h 127.0.0.1 -U postgres -d "$db" --exit-on-error /tmp/rds-$db.pgdump
done
```

Notes:
- Restore as the `postgres` superuser so object **owners** (`aggregator`) resolve
  — do **not** pass `--no-owner`.
- `--exit-on-error` makes a clean restore fail loudly instead of silently.

### B3. Restore `dpg` — skipping the PostGIS `spatial_ref_sys` data

```bash
# Build a restore list that excludes ONLY the spatial_ref_sys table data,
# keeping everything else (including the HNSW index).
kubectl -n "$CS_NS" exec "$POD" -- sh -c \
  "pg_restore --list /tmp/rds-dpg.pgdump | grep -v 'TABLE DATA public spatial_ref_sys' > /tmp/dpg.toc"

kubectl -n "$CS_NS" exec "$POD" -- env PGPASSWORD="$PGPW" \
  pg_restore -h 127.0.0.1 -U postgres -d dpg -L /tmp/dpg.toc --exit-on-error /tmp/rds-dpg.pgdump
```

Why: `dpg` uses PostGIS. `spatial_ref_sys` is already populated by the extension
and is owned by RDS's `rdsadmin` role (which doesn't exist in-cluster), so its
data must be excluded. All app tables, indexes (incl. the pgvector HNSW index)
and constraints still restore.

> If the HNSW `CREATE INDEX` crashes the server (SIGILL), the target is running a
> non-portable pgvector build — see gotcha #6. It must run the portable image.

---

## Part C — Validate

### C1. Row-count parity (source vs target)

```bash
for db in $DBS; do
  # target counts via the same helper, but against the in-cluster server
  q=$(kubectl -n "$CS_NS" exec "$POD" -- env PGPASSWORD="$PGPW" psql -U postgres -d "$db" -tAc \
     "SELECT string_agg(format('SELECT %L AS t, count(*) AS c FROM %I.%I', n.nspname||'.'||c.relname, n.nspname, c.relname), ' UNION ALL ') FROM pg_class c JOIN pg_namespace n ON n.oid=c.relnamespace WHERE c.relkind='r' AND n.nspname NOT IN ('pg_catalog','information_schema');")
  kubectl -n "$CS_NS" exec "$POD" -- env PGPASSWORD="$PGPW" psql -U postgres -d "$db" -tAF'|' \
     -c "SELECT t,c FROM ($q) s ORDER BY t;" > "$WORKDIR/incluster-$db-rowcounts.txt"

  if diff -q "$WORKDIR/rds-$db-rowcounts.txt" "$WORKDIR/incluster-$db-rowcounts.txt" >/dev/null; then
    echo "✅ $db IDENTICAL"
  else
    echo "❌ $db DIFFERS:"; diff "$WORKDIR/rds-$db-rowcounts.txt" "$WORKDIR/incluster-$db-rowcounts.txt"
  fi
done
```

### C2. Extensions + HNSW index present (dpg)

```bash
kubectl -n "$CS_NS" exec "$POD" -- env PGPASSWORD="$PGPW" psql -U postgres -d dpg -tAc \
  "SELECT extname,extversion FROM pg_extension WHERE extname IN ('vector','postgis');"
kubectl -n "$CS_NS" exec "$POD" -- env PGPASSWORD="$PGPW" psql -U postgres -d dpg -tAc \
  "SELECT indexname FROM pg_indexes WHERE indexdef ILIKE '%hnsw%';"
```

### C3. Signals sanity (the network_service org id resolves)

```bash
kubectl -n "$CS_NS" exec "$POD" -- env PGPASSWORD="$PGPW" psql -U postgres -d dpg -tAc \
  "SELECT id FROM organization WHERE type='network_service' ORDER BY created_at LIMIT 1;"
```

---

## Part D — Cleanup

```bash
# remove dumps from the target pod
kubectl -n "$CS_NS" exec "$POD" -- sh -c 'rm -f /tmp/rds-*.pgdump /tmp/dpg.toc'
# delete the throwaway client pod
kubectl -n "$CS_NS" delete pod pgclient
# your local backups remain in $WORKDIR
```

---

## Appendix A — Live migration: freezing writes

If this backup/restore is a **cutover** (not just a backup), take the
authoritative dump **after** stopping app writes, so nothing is lost:

```bash
# record current replica counts first
kubectl -n aggregator get deploy -o custom-columns=NAME:.metadata.name,R:.spec.replicas --no-headers
kubectl -n signals    get deploy -o custom-columns=NAME:.metadata.name,R:.spec.replicas --no-headers

# freeze writes
kubectl -n aggregator scale deploy --all --replicas=0
kubectl -n signals    scale deploy --all --replicas=0
# wait until no app pods remain, THEN run Part A (dump) and Part B (restore)

# after cutover, restore replicas. NOTE: signals-api and aggregator-api are
# HPA-managed (minReplicas 2) and a redeploy won't lift them off 0 if metrics
# are unavailable — scale them explicitly:
kubectl -n signals    scale deploy signals-api    --replicas=2
kubectl -n aggregator scale deploy aggregator-api --replicas=2
```

## Appendix B — Restoring into a *fresh* database (no initdb)

If the target database does **not** already exist (no `deploy_common_services`
initdb), create the role and empty DB first, then restore — the dump itself
creates the schema, extensions and data:

```bash
psql -U postgres -c "CREATE ROLE dpg LOGIN PASSWORD '<dpg-password>';"
psql -U postgres -c "CREATE DATABASE dpg OWNER dpg;"
# then run the Part B restore for that db (still exclude spatial_ref_sys for dpg)
```

Get the role passwords from the secret:
```bash
kubectl -n common-services get secret data-postgres -o jsonpath='{.data.aggregator-password}' | base64 -d
kubectl -n common-services get secret data-postgres -o jsonpath='{.data.dpg-password}'        | base64 -d
```

## Appendix C — Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `pg_dump: server version mismatch` | Client older than server. Use the `postgres:17-alpine` pod (step 3), not your laptop. |
| `server closed the connection unexpectedly` while `CREATE INDEX ... hnsw` | Non-portable pgvector on a non-AVX-512 CPU. Target must run the portable image (gotcha #6). |
| `duplicate key ... spatial_ref_sys` / `role "rdsadmin" does not exist` | You restored `dpg` without the TOC filter. Redo B3 with `-L /tmp/dpg.toc`. |
| `permission denied` for the app role after restore | You used `--no-owner`. Re-restore as `postgres` **without** `--no-owner` so tables are owned by `aggregator`/`dpg`. |
| Row counts differ on `dpg.spatial_ref_sys` | Expected to be equal (~8500) because the extension repopulates it; if not, the extension didn't create (check `\dx` in dpg). |
| Can't reach the cluster API (`i/o timeout`) | Private EKS endpoint — connect the VPN first. |
