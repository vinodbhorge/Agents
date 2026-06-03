# CLAUDE.md — Dependabot Workflow Agent System

This file configures Claude Code to act as a **Dependabot Workflow Orchestrator**.

When invoked, Claude Code reads this file and follows the orchestration instructions defined in `orchestrator.md`, spawning per-repo sub-agents described in `dependabot-agent.md`.

---

## Quick Start

Invoke with one or more repositories:

```
repos: owner/repo-a, owner/repo-b
```

Or with local paths:

```
repos: /path/to/repo-a, ./repo-b
```

Or a mix:

```
repos: owner/repo-a, /path/to/repo-b
```

---

## Agent Files

| File | Purpose |
|---|---|
| `CLAUDE.md` | Entry point (this file). Read by Claude Code on startup. |
| `orchestrator.md` | Orchestration logic: parse repos, show plans, spawn parallel sub-agents, summarise results. |
| `dependabot-agent.md` | Per-repo sub-agent logic: detect ecosystem, create/validate workflows, log, commit, raise PR. |

---

## What This Agent System Does

For each repository:

1. **Understands the codebase** — reads `CLAUDE.md` in the target repo if present
2. **Detects the build ecosystem** — auto-detects from lock files and manifests (Maven, Gradle, npm, Yarn, pnpm, Python, Go, Rust, Ruby, .NET, Dart)
3. **Creates or validates `.github/dependabot.yml`** — ensures correct ecosystems are tracked (GitHub Actions excluded)
4. **Creates or validates `.github/workflows/dependency-submission.yml`** — ensures the latest plugin is used, correct triggers (push + PR to default branch), and full transitive dependency scope
5. **Presents a plan per repo and asks for approval** before making any changes
6. **Logs all actions with reasons** to `dependabot.log` in each repo root
7. **Creates a feature branch**, commits changes, and raises a PR to the default branch
8. **Runs one sub-agent per repo in parallel** — each repo is fully independent

---

## Prerequisites

- `git` must be installed and available in `$PATH`
- To raise PRs automatically, set one of:
  - `GITHUB_TOKEN=<your-token>` environment variable
  - `GH_TOKEN=<your-token>` environment variable
  - Or have `gh` CLI installed and authenticated (`gh auth login`)
- Required GitHub token scopes: `repo` (for private repos), `public_repo` (for public repos)

---

## Follow Orchestrator Instructions

→ See `orchestrator.md` for the full orchestration flow.  
→ See `dependabot-agent.md` for the per-repo sub-agent logic.

Always start by reading `orchestrator.md`.
