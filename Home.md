# AAA — Software Development Standards Dashboard

**`AAA-Software-Development-standards-dashboard`** (`Robert-Velhorst/AAA-Software-Development-standards-dashboard`) is an open-source (`Apache-2.0`) **100% passive, read-only engineering standards and compliance scoreboard** designed to give engineering leads, portfolio maintainers, and external contributors a unified view of multi-repository health.

> [!IMPORTANT]
> **Build Reality Notice:** As recorded in [`docs/MASTER_PLAN.md`](https://github.com/Robert-Velhorst/AAA-Software-Development-standards-dashboard/blob/main/docs/MASTER_PLAN.md) and [`dev/FEATURES.md`](https://github.com/Robert-Velhorst/AAA-Software-Development-standards-dashboard/blob/main/dev/FEATURES.md), this repository is currently at stage **`01 - Empty Skeleton (0%)` (`Spec Only`)** with **14 tracked governance and specification files** and **0 lines of runtime application code (`0` LOC)**. Every runtime module described across this wiki clearly distinguishes **existing checked-in artifacts** from **planned implementation targets** defined in `docs/MASTER_PLAN.md`.

## Operational Purpose & Problem Solved

Manually tracking engineering hygiene across dozens of repositories via point-in-time spreadsheets quickly becomes stale and misses regressions between audit cycles. `AAA` solves five recurring multi-repository pain points:

1. **Silent CI & Advisory Decay:** Surfaces failing GitHub Actions workflows, repositories with `No CI`, and open Dependabot security advisories (`critical`, `high`, `medium`, `low`) without manual tab-by-tab inspection.
2. **Governance & Documentation Drift:** Verifies presence and baseline quality of `LICENSE`, `README.md`, `SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `PROJECT_DIRECTION.md`, `docs/MASTER_PLAN.md`, `dev/FEATURES.md`, and `dev/TEST-RESULTS.md`.
3. **Deployment-Target Violations:** Enforces `DEPLOYMENT_TARGET.md` rules by flagging prohibited serverless or public-tunnel artifacts such as `vercel.json` or `.vercel/` directories on deployable service repositories.
4. **Unlabeled Roadmap & ProjectV2 Blind Spots:** Reads GitHub ProjectV2 board items and open issues via GraphQL/REST to surface unlabeled `[S*-01]` or `[FEAT-*]` roadmap issues without mutating remote boards.
5. **Local & 4-Pillar Audit Visibility:** Accepts authenticated `PortfolioSnapshotImportV1` JSON uploads so offline 21-layer 4-Pillar verification suites and local clean/dirty git worktree states appear alongside live GitHub telemetry.

## Locked Authoritative Direction (`2026-11-25`)

Per `PROJECT_DIRECTION.md` and `DEPLOYMENT_TARGET.md`, every architectural and product boundary is locked:

| Dimension | Locked Decision |
| --- | --- |
| **Classification** | 100% Passive Read-Only Compliance Scoreboard (`Apache-2.0`) |
| **Pricing & Governance** | Non-commercial open-source tooling (zero SaaS multi-tenancy or billing gateways) |
| **Write Authority** | **Zero GitHub write permissions** — never pushes commits, opens PRs, or creates issues |
| **Orchestration Scope** | **Zero coding-agent orchestration** and zero sprint/effort forecasting; provides copyable local hints only |
| **Public Sanitization (`DIR-00`)** | Public `Apache-2.0` repo validated strictly against synthetic fixtures (`example-org/*`) with zero private repo names, IPs, Drive links, or personal emails in git |
| **Target Stack** | `Node.js 22 LTS` + `Fastify 5` + `SQLite 3 WAL` (`better-sqlite3`) + `Zod` + `React 19` + `Vite` + `Caddy 2` |
| **Production Hosting** | Self-hosted **Hetzner EU** behind authenticated operator access and Caddy TLS (`<= 256 MB` steady-state RAM target) |

## High-Level System Overview

```mermaid
flowchart LR
    OP["Operator Browser (React 19 + Vite)"] -->|"HTTPS / HTTP3 + Auth Cookie"| CADDY["Caddy 2 Proxy (TLS + HSTS + CSP)"]
    CADDY -->|"127.0.0.1:8080"| API["Fastify 5 Server (Node.js 22)"]
    CLI["External Audit CLI (4-Pillar JSON)"] -->|"POST /api/v1/imports/snapshot"| API
    API --> AUTH["Argon2id Session + CSRF Guard"]
    API --> ENGINE["Standards Rule Evaluator (Zod)"]
    API --> COLLECTOR["Read-Only GitHub Collector (ETag + GraphQL)"]
    COLLECTOR -->|"Read-Only REST/GraphQL (Allowlisted)"| GH["api.github.com (Mocked in Synthetic Mode)"]
    ENGINE --> DB["SQLite 3 WAL (aaa.sqlite + Backups)"]
    COLLECTOR --> DB
```

## Wiki Guided Tour

- **[[Getting Started|Getting-Started]]** — Prerequisites, inspecting the current specification skeleton, and running the planned synthetic local workflow (`AAA_ENV=synthetic`).
- **[[Architecture & Codebase Map|Architecture-and-Codebase-Map]]** — Inventory of the 14 existing repository files, planned TypeScript monorepo layout (`packages/schema`, `apps/server`, `apps/web`, `ops/hetzner`), and the 10-table SQLite WAL schema.
- **[[Core Features & Workflows|Core-Features-and-Workflows]]** — Honest breakdown of Implemented vs Partial vs Planned vs Deliberately Excluded capabilities, end-to-end execution flows, rule IDs, and REST/SSE contracts.
- **[[Configuration & Integrations|Configuration-and-Integrations]]** — Environment variable catalog, runtime secret isolation, GitHub `ETag`/circuit-breaker mechanics, `PortfolioSnapshotImportV1`, and read-only MCP boundaries.
- **[[Deployment & Operations|Deployment-and-Operations]]** — Hetzner EU hosting mandate, Docker + Caddy 2 topology, SQLite online `.backup` and restore drills, Prometheus `/metrics`, and incident kill-switches.
- **[[Testing, CI & Quality Gates|Testing-CI-and-Quality-Gates]]** — Baseline verification status from `dev/TEST-RESULTS.md` and the planned 4-Pillar CI pipeline (Vitest, Playwright + `axe-core`, Semgrep, `gitleaks`, Trivy, and sub-10ms benchmarks).
- **[[Roadmap & Backlog|Roadmap-and-Backlog]]** — Project `#46` structure (`9` Epics, `4` Milestones, `105` open issues), sequenced directives `DIR-00` through `DIR-08`, gap closures, and retired non-goals.
