# Getting Started

This guide explains how to inspect the current `AAA-Software-Development-standards-dashboard` repository and how the local developer workflow is structured for the ratified `Node.js 22 + Fastify 5 + SQLite WAL + React 19 + Vite` implementation.

## Current State vs. Target Runtime

Before running any build or package commands, note the current stage of the repository:

- **Current Checked-In State (`01 - Empty Skeleton`):** The repository contains **14 governance, planning, and template files** (`README.md`, `PROJECT_DIRECTION.md`, `DEPLOYMENT_TARGET.md`, `LICENSE`, `SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `dev/FEATURES.md`, `dev/TEST-RESULTS.md`, `docs/MASTER_PLAN.md`, and `.github/*`). There is **no `package.json`, lockfile, Dockerfile, or application source code committed yet**.
- **First Code Milestone (`DIR-01` / `#5 [S0-01]`):** Ratifies `docs/adr/0001-runtime-stack.md`, initializes npm workspaces (`packages/schema`, `apps/server`, `apps/web`), adds `.gitignore` rules, and wires the synthetic local dev loop.

## Prerequisites

For inspecting the specification today, you only need `git` and a text editor or Markdown viewer. When building and verifying the target monorepo (`DIR-01` onward), target environments require:

| Tool | Target Version / Role | Notes |
| --- | --- | --- |
| **Node.js** | `22 LTS` | Primary backend (`Fastify 5`) and frontend build (`Vite`) runtime |
| **npm** | Bundled with Node 22 | Manages monorepo workspaces (`packages/*`, `apps/*`) |
| **SQLite 3** | Embedded via `better-sqlite3` + CLI `sqlite3` | Required for WAL queries and `.backup` / `PRAGMA integrity_check` verification |
| **Docker & Compose** | Docker Engine + Compose v2 | Needed for `ops/hetzner/compose.hetzner.yml` and Caddy TLS container verification (`DIR-06`) |
| **Security & Hygiene Tools** | `gitleaks`, `rg` (ripgrep) | Used to verify `DIR-00` zero-leak sanitization across commits and fixtures |

## Inspecting the Repository Today

Clone the public repository and review the canonical specification and governance files:

```bash
git clone https://github.com/Robert-Velhorst/AAA-Software-Development-standards-dashboard.git
cd AAA-Software-Development-standards-dashboard
```

Key entry-point documents to read first:

1. `PROJECT_DIRECTION.md` — Locked product boundaries (`Apache-2.0`, 100% passive read-only scoreboard, Hetzner EU target, synthetic-only public development).
2. `DEPLOYMENT_TARGET.md` — Binding Hetzner-only production hosting mandate and ban on Vercel/public-tunnel production deployments.
3. `docs/MASTER_PLAN.md` — Full 723-line technical specification including SQLite DDL, REST/SSE API contracts, rule catalog, and `DIR-00`–`DIR-08` directives.
4. `dev/FEATURES.md` & `dev/TEST-RESULTS.md` — Feature status inventory (`0` built, `50` planned, `9` excluded) and verified test baseline (`No CI` / `0` executable suites).
5. `CONTRIBUTING.md` & `.github/pull_request_template.md` — Contribution checklist and synthetic-example rules.

## Planned Local Synthetic-First Workflow (`DIR-01`+)

Once `DIR-01` and `[GAP-01]` (`aaa-cli`) are implemented, contributors will develop and test locally **without GitHub tokens or private repository data** using deterministic synthetic fixtures (`example-org/example-repo-a`, `example-org/portfolio-service-1`):

```bash
# Install monorepo dependencies deterministically
npm ci

# Seed local ephemeral SQLite DB with synthetic portfolio fixtures
npm run seed:synthetic

# Start Fastify 5 API + React 19 Vite dev server in synthetic mode (no outbound GitHub calls)
npm run dev:synthetic
```

Additional planned `aaa-cli` commands specified in `docs/MASTER_PLAN.md` (Section 5.4) and `[GAP-01]`:

- `npm run sync:once` — Executes a single headless read-only ingestion pass (useful for cron validation or mocked integration tests).
- `npm run import:snapshot -- --file ./sample.json` — Validates a `PortfolioSnapshotImportV1` payload via Zod and persists 4-Pillar audit rows into local SQLite.
- `npm run bench:db` — Gate 3 (`DIR-08`) benchmark verifying `p95 <= 10ms` SQLite read latency across `100` repos × `180` snapshots (`18,000` rows).

## Verification & Common Pitfalls

Planned CI verification commands (once `DIR-01`–`DIR-07` land):

```bash
npm run lint
npm run typecheck
npm test
npx playwright test
```

### Common Pitfalls to Avoid

- **Do Not Expect Running Code Yet:** Attempting `npm install` on `main` right now will fail because `package.json` is scheduled for `DIR-01` (`#5 [S0-01]`).
- **Never Commit Private Targets or Credentials:** `CONTRIBUTING.md` and `PROJECT_DIRECTION.md` strictly forbid real repo inventories, server IPs, personal emails, Drive URLs, or tokens anywhere in git history, tests, or screenshots. Always use `example-org/*` synthetic fixtures.
- **Respect Fail-Closed Production Guards:** In the target design, setting `AAA_ENV=production` without `AAA_SESSION_SECRET` (`>= 32` random bytes) and `AAA_OPERATOR_PASSWORD_HASH` causes the server to exit with status `1` immediately. Use `AAA_ENV=synthetic` for local development.
- **No Unapproved Hosting Files:** Never add `vercel.json` or `.vercel/` configurations; `DEPLOYMENT_TARGET.md` bans serverless production deployments and the planned `DEP-001` rule flags them as critical drift.
