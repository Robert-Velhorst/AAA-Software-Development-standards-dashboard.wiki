# Architecture and Codebase Map

This page maps both the **14 existing checked-in files** in `AAA-Software-Development-standards-dashboard` and the **planned unified TypeScript monorepo architecture** specified in `docs/MASTER_PLAN.md` (Sections 5.1–5.3).

## Current Checked-In Repository Map (`14` Files, `0` LOC)

Every file currently tracked on `main` belongs to governance, issue/PR scaffolding, or technical planning:

| Path | Status | Purpose |
| --- | --- | --- |
| `README.md` | Existing | Entry point with locked `2026-11-25` Authoritative Direction summary and links to spec and dev logs |
| `PROJECT_DIRECTION.md` | Existing | Locked product scope (`Apache-2.0`, 100% passive read-only, synthetic fixtures, Hetzner EU) |
| `DEPLOYMENT_TARGET.md` | Existing | Binding Hetzner production target and permanent prohibition of Vercel/serverless hosting |
| `LICENSE` | Existing | Canonical `Apache-2.0` open-source license |
| `SECURITY.md` | Existing | Private vulnerability reporting policy (blocks public exploit/secret disclosure) |
| `CONTRIBUTING.md` | Existing | Contributor guidelines enforcing synthetic examples and verification reporting |
| `CODE_OF_CONDUCT.md` | Existing | Community conduct policy (personal contact email sanitized `2026-11-25`) |
| `docs/MASTER_PLAN.md` | Existing | Canonical 723-line technical & feature specification (`2026-11-25` alignment) |
| `dev/FEATURES.md` | Existing | Master capability checklist (`0` working, `0` partial, `50` planned, `9` excluded) |
| `dev/TEST-RESULTS.md` | Existing | Verification evidence log (`3762c4972faf`: `No CI`, `0` executable test suites) |
| `.github/dependabot.yml` | Existing | Weekly `github-actions` ecosystem update schedule (limit `10` open PRs) |
| `.github/pull_request_template.md` | Existing | PR verification checklist (no secrets, security/migration review, docs updated) |
| `.github/ISSUE_TEMPLATE/bug_report.yml` | Existing | Structured bug form warning against committing secrets or private production records |
| `.github/ISSUE_TEMPLATE/feature_request.yml` | Existing | Structured feature request form aligned with passive compliance goals |

## Planned Monorepo & Module Map (`DIR-01` – `DIR-08`)

Per `docs/MASTER_PLAN.md` Section 5.2, the target application is organized into three npm workspaces plus Hetzner operations templates (`[PLANNED]` until `DIR-01`+ lands):

```text
AAA-Software-Development-standards-dashboard/
├── .github/workflows/
│   ├── ci.yml                         # [PLANNED DIR-01] 4-Pillar verification CI
│   └── container-publish.yml          # [PLANNED DIR-06] GHCR image build + Trivy scan
├── docs/
│   ├── MASTER_PLAN.md                 # [EXISTING] Canonical spec
│   ├── HETZNER_DEPLOY.md              # [PLANNED DIR-06] Cutover, backup & rollback guide
│   └── adr/0001-runtime-stack.md      # [PLANNED DIR-01] Ratified Node 22 + Fastify 5 + SQLite ADR
├── packages/schema/                   # [PLANNED DIR-01] Shared Zod contracts & rule catalog
│   ├── rules/default-rules.yaml       # Declarative rules (CI-001..RDM-001)
│   └── src/
│       ├── index.ts
│       ├── standards.ts               # Rule, Evaluation & Score Zod schemas
│       ├── snapshot.ts                # PortfolioSnapshotImportV1 contract
│       └── fixtures/synthetic.ts      # Deterministic example-org/* demo data
├── apps/server/                       # [PLANNED DIR-01..04] Fastify 5 API + SQLite + Collectors
│   └── src/
│       ├── index.ts                   # Entrypoint & fail-closed bootstrap
│       ├── app.ts                     # Fastify builder, security headers & static UI serving
│       ├── config/env.ts              # Strict Zod env parser (production vs synthetic)
│       ├── config/targets.ts          # Runtime targets.yaml loader (outside git)
│       ├── db/client.ts               # better-sqlite3 WAL connection + pragmas
│       ├── db/migrate.ts              # Transactional SQL migration runner
│       ├── db/migrations/0001_init.sql
│       ├── auth/session.ts            # Argon2id/scrypt verify, HttpOnly cookies, CSRF
│       ├── auth/middleware.ts         # Session & login rate-limit guards
│       ├── github/client.ts           # ETag cache, SSRF allowlist & rate-limit circuit breaker
│       ├── github/collectors/         # docs.ts, ci.ts, security.ts, deployment.ts, projectv2.ts
│       ├── github/sync-runner.ts      # Bounded concurrency (default 3) & fault quarantine
│       ├── engine/evaluator.ts        # Deterministic weighted scoring engine
│       ├── imports/snapshot.ts        # 4-Pillar & worktree JSON snapshot importer
│       ├── events/sse.ts              # [GATE 3 DIR-08] Live SSE event bus
│       └── routes/                    # health, auth, dashboard, repos, sync, imports, standards
├── apps/web/                          # [PLANNED DIR-05] React 19 + TypeScript + Vite SPA
│   ├── src/
│   │   ├── App.tsx
│   │   ├── api/client.ts              # Typed fetch wrapper + CSRF + Gate 3 SWR
│   │   ├── pages/                     # LoginPage, DashboardPage, RepoDetailPage, StandardsPage
│   │   └── components/                # ComplianceBadge, PillarGrid, TrendSparkline, SyncBanner
│   └── e2e/                           # [PLANNED DIR-07] Playwright + axe-core WCAG 2.2 AA
└── ops/hetzner/                       # [PLANNED DIR-06]
    ├── Dockerfile                     # Multi-stage non-root node:22-alpine (UID 10001)
    ├── compose.hetzner.yml            # App + Caddy 2 isolated Docker bridge network
    ├── Caddyfile                      # Automatic TLS, HTTP/3 QUIC, HSTS/CSP
    ├── backup.sh                      # SQLite .backup + integrity_check + encryption
    └── targets.example.yaml           # Synthetic inventory template
```

*(Note: `docs/MASTER_PLAN.md` Section 5.1 allows `DIR-01` ADR-0001 to swap `apps/server/` to Go `chi` + `modernc.org/sqlite` only if the exact SQLite schema, HTTP/SSE contracts, and React/Playwright frontend are preserved; the primary baseline is `Node.js 22 + Fastify 5`.)*

## Data Architecture & SQLite WAL Schema (`0001_init.sql`)

To keep Hetzner memory footprints at or below `256 MB` RAM with zero managed-database overhead, persistence uses embedded `SQLite 3` configured with `PRAGMA journal_mode = WAL; PRAGMA foreign_keys = ON; PRAGMA busy_timeout = 5000;`.

The planned `0001_init.sql` schema defines **10 normalized tables** and **6 covering indexes** designed for sub-`10ms` dashboard read queries across `100+` repositories × `180+` daily snapshots (`18,000+` rows):

- **Core Inventory & Sync State:** `repositories` (slug, category `service|library|cli|spec`, expected hosting, `etag_repo`, `etag_issues`, `last_sync_status`, `latest_score`, `latest_tier`), `sync_runs` (`scheduled|manual|cli`, status `running|completed|partial|failed|paused`, rate limit remaining).
- **Compliance Snapshots & Evidence:** `repo_snapshots` (indexed by `(repo_id, captured_at DESC)`, storing overall + 4 category sub-scores, `ci_pass_rate_20`, advisory severity counts, `spdx_license`, `branch_protected`, `unlabeled_roadmap_issues`, `has_vercel_drift`, `worktree_state`) and `rule_evaluations` (indexed by `(snapshot_id, status)`, storing `rule_id`, `pillar`, `severity`, `status`, `weight`, `message`, `remediation_hint`).
- **Domain Telemetry Tables:** `ci_workflow_runs` (`UNIQUE(repo_id, github_run_id)`), `security_advisories` (`UNIQUE(repo_id, alert_number)`), `four_pillar_audits` (`confirmed_layers`, `needed_layers`, `p1_summary`..`p4_summary`, `cells_json`), and `project_v2_items` (`UNIQUE(repo_id, item_id)`).
- **Security & Audit Tables:** `operator_sessions` (SHA-256 hashed 32-byte token ID, `csrf_token`, `expires_at`) and `audit_events` (`actor`, `action`, `target_slug`, `outcome`, `occurred_at`).

## System Data-Flow Diagram

```mermaid
flowchart TD
    SCHED["In-Process Cron or Manual Sync"] -->|"Checks INGESTION_PAUSED"| RUNNER["Sync Runner (Bounded Concurrency = 3)"]
    RUNNER -->|"ETag If-None-Match + Rate-Limit Guard"| GHAPI["GitHub REST & GraphQL Collectors"]
    GHAPI -->|"docs / ci / security / deployment / projectv2"| EVAL["Deterministic Standards Evaluator"]
    EXT["External 4-Pillar Audit Runner"] -->|"Bearer Token + Zod Validation"| IMP["Snapshot Importer (PortfolioSnapshotImportV1)"]
    EVAL -->|"Atomic SQLite Transaction"| SQLITE["SQLite WAL (repo_snapshots & rule_evaluations)"]
    IMP -->|"Upsert 4-Pillar & Worktree State"| SQLITE
    SQLITE -->|"Sub-10ms Covering-Index Queries"| REST["Fastify REST & SSE Endpoints (/api/v1/*)"]
    REST -->|"Session Cookie + CSRF Protected"| UI["React 19 Compliance Matrix & Repo Drilldown"]
```
