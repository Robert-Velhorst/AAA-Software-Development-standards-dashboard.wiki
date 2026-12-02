# Core Features and Workflows

This page documents the exact capability status of `AAA-Software-Development-standards-dashboard` grounded in `dev/FEATURES.md` and `docs/MASTER_PLAN.md`, followed by the end-to-end operator and collector workflows.

## Honest Capability Status Summary

Because `AAA` is currently an empty application skeleton (`14` governance/spec files, `0` LOC), **no runtime features are built yet**:

| Status | Count (per `dev/FEATURES.md`) | Meaning & Current Evidence |
| --- | ---: | --- |
| **Implemented / Working (`✅`)** | `0` runtime features | Governance foundation (`LICENSE` Apache-2.0, `SECURITY.md`, `CONTRIBUTING.md`, `DEPLOYMENT_TARGET.md`, `PROJECT_DIRECTION.md`, `docs/MASTER_PLAN.md`, `.github/*`) is checked in; `CODE_OF_CONDUCT.md` personal email sanitization completed `2026-11-25` and Vercel configs were removed via PR `#3` (`084a164`). |
| **Partial / Manual (`🟡`)** | `1` governance track (`FEAT-15` / `DIR-00`) | `CODE_OF_CONDUCT.md` is sanitized, while `[FEAT-HYG-01]` remains open to add CI `gitleaks`/regex checks, label legacy issues `#5`–`#11`, and enable `main` branch protection. (`dev/FEATURES.md` lists `0` partial code modules.) |
| **Planned in Backlog (`⬜`)** | `50` functional items (`FEAT-01`–`FEAT-14`) | Full `Node 22 + Fastify 5 + SQLite WAL + React 19 + Caddy 2` platform across `STD-01..08`, `ING-01..11`, `SEC-01..05`, `HET-01..05`, `REM-01/05`, `UIX-01..08`, `OPS-01..04`, `QAL-01..03`, `AGT-03..04`, `INT-01..02`, `ARC-01`, `DAT-01`. Note: `FEAT-14` (`#11 [SPEED-01]`) is deferred to Gate 3 (`DIR-08`). |
| **Deliberately Excluded (`⛔`)** | `9` non-goals | Hard boundaries: zero secret commits (`SEC-03`), zero Vercel/serverless prod hosting (`HET-03`), zero SaaS billing (`OPS-06`), zero remote repo writes (`REM-03`), plus superseded issues `#24`, `#46`, `#47`, `#52`, `#53`. |

## Planned End-to-End Workflows (`docs/MASTER_PLAN.md` Section 4.1)

### 1. Fail-Closed Bootstrap & Operator Authentication (`FEAT-02`, `FEAT-03`)

- **Startup Guard:** In `AAA_ENV=production`, the server aborts with exit code `1` if `AAA_SESSION_SECRET` (`>= 32` random bytes), `AAA_OPERATOR_PASSWORD_HASH` (Argon2id/scrypt) or OIDC config, or runtime `AAA_TARGETS_PATH` is missing. In `AAA_ENV=synthetic`, outbound GitHub calls are disabled and synthetic `example-org/*` fixtures are seeded locally.
- **Session & CSRF Protection:** Only `GET /api/healthz` and `POST /api/v1/auth/login` are unauthenticated. Logins are rate-limited (`5` attempts per `15` minutes per IP with exponential lockout) and issue `HttpOnly`, `Secure`, `SameSite=Strict` cookies backed by hashed tokens in `operator_sessions` (`12h` idle / `7d` absolute expiry) plus a synchronizer `X-CSRF-Token` for all state-changing routes.

### 2. Read-Only GitHub Ingestion & Fault Quarantine (`FEAT-04` – `FEAT-08`)

Triggered by an internal scheduler (planned `15m` CI/PR cadence, `60m` full sweep) or manual `POST /api/v1/sync/run` (unless `INGESTION_PAUSED=true`):

1. Loads active targets from runtime `targets.yaml` / `repositories` table with bounded concurrency (default `3` workers).
2. Checks `X-RateLimit-Remaining`; if `<= 150`, pauses non-urgent jobs until reset and records `rate_limited_partial`.
3. Fetches `GET /repos/{owner}/{repo}` using stored `etag_repo` (`304 Not Modified` costs zero quota) and executes five specialized collectors:
   - `docs.ts`: Checks `LICENSE` (SPDX), `README.md` (`>= 500` bytes), `SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `PROJECT_DIRECTION.md`, `docs/MASTER_PLAN.md`, `dev/FEATURES.md`, `dev/TEST-RESULTS.md`, and branch protection (degrading `403` to `unknown_insufficient_scope`).
   - `ci.ts`: Polls `/actions/runs?per_page=20` for rolling `N=20` pass rate, consecutive failures, and `No CI` detection (`[FEAT-ING-10]`).
   - `security.ts`: Fetches `/dependabot/alerts?state=open&per_page=100` grouped by `critical`, `high`, `medium`, `low` (with `403` `insufficient_scope` fallback).
   - `deployment.ts`: Verifies `DEPLOYMENT_TARGET.md` and scans for prohibited `vercel.json` / `.vercel/` drift on applicable `service` repos.
   - `projectv2.ts`: Batches GraphQL ProjectV2 fields and scans open issues to count `unlabeled_roadmap_issues` (`labels.length === 0` on `[S*-01]` / `[FEAT-*]` titles).
4. **Fault Quarantine:** Single-repo `404` or `5xx` errors record `repo_sync_error` for that repository without aborting healthy sibling repositories.

### 3. Deterministic Standards Evaluator (`FEAT-01`)

Each repository is scored (`0–100`, tiered `Green 85–100`, `Amber 60–84`, `Red 0–59`) against `packages/schema/rules/default-rules.yaml`, applying `repo_category` applicability so libraries or specs are not penalized for service-only rules:

| Rule ID | Pillar | Severity (Weight) | Deterministic Check |
| --- | --- | --- | --- |
| `CI-001` | `ci` | `high` (`15`) | Default branch has active GitHub Actions workflow (`fail` if `No CI` on non-spec repos) |
| `CI-002` | `ci` | `high` (`15`) | Rolling last-20 pass rate `>= 90%` (`warn` `70–89%`, `fail` `< 70%`) |
| `SEC-001` | `security` | `critical` (`20`) | Zero open `critical` Dependabot advisories |
| `SEC-002` | `security` | `high` (`10`) | Zero open `high` Dependabot advisories (`warn` `1–2`, `fail` `>= 3`) |
| `SEC-003` | `security` | `medium` (`5`) | `SECURITY.md` present and `branch_protection` enabled |
| `DOC-001` | `docs` | `high` (`10`) | Valid OSI SPDX `LICENSE` file present |
| `DOC-002` | `docs` | `medium` (`10`) | Non-stub `README.md` (`>= 500` bytes), `CONTRIBUTING.md`, `docs/MASTER_PLAN.md` |
| `DOC-003` | `docs` | `low` (`5`) | `dev/FEATURES.md` and `dev/TEST-RESULTS.md` present with evidence |
| `DEP-001` | `deployment` | `high` (`10`) | `DEPLOYMENT_TARGET.md` present; zero `vercel.json` / `.vercel/` drift (`service` repos) |
| `RDM-001` | `roadmap` | `low` (`5`) | `[S*-01]` milestone issues carry non-empty GitHub labels |

### 4. External 4-Pillar Snapshot Import (`FEAT-09`)

External local or CI audit tools post `PortfolioSnapshotImportV1` JSON payloads to `POST /api/v1/imports/snapshot` using a scoped bearer token (`AAA_SNAPSHOT_IMPORT_TOKEN`). Validated payloads update `four_pillar_audits` (21-layer `p1_*`–`p4_*` matrix) and `worktree_state` (`clean`/`dirty`) without overwriting live GitHub sync timestamps.

### 5. Exception-First Dashboard & Passive Hints (`FEAT-10`, `FEAT-11`, `FEAT-14`)

- **Portfolio Matrix (`DashboardPage`):** KPI summary cards, `STALE DATA` freshness banner (triggered if last sync exceeds `2x` sync interval), filterable `Red/Amber/Green` matrix, and manual sync trigger.
- **Per-Repo Drilldown (`RepoDetailPage`):** Rule-by-rule evaluations, **copyable passive remediation hints** (`[FEAT-REM-03]`, zero remote writes), recent 20 CI runs, open CVEs, ProjectV2 items, 21-layer `PillarGrid`, and 30-day score trend.
- **Gate 3 Live Updates (`#11 [SPEED-01]`):** Authenticated SSE stream (`GET /api/v1/events/stream`) emitting `sync_started`, `repo_updated`, `sync_completed`, and `30s` `heartbeat` events for SWR client refresh.

## Planned REST & SSE API Surface (`apps/server`)

| Method & Path | Auth | Purpose |
| --- | --- | --- |
| `GET /api/healthz` | None | Minimal liveness probe (`{"status":"ok","db":"ok"}`) |
| `POST /api/v1/auth/login` | Public (rate-limited) | Operator login returning CSRF token + `Set-Cookie` |
| `POST /api/v1/auth/logout` | Session + CSRF | Destroys current `operator_sessions` row (`204`) |
| `GET /api/v1/auth/me` | Session | Verifies active session and returns CSRF token |
| `GET /api/v1/dashboard/summary` | Session | KPI strip, histogram, stale warnings |
| `GET /api/v1/repos` | Session | Filterable/sortable portfolio matrix (`?tier=&category=&q=&sort=`) |
| `GET /api/v1/repos/:owner/:name` | Session | Full repo drilldown, evaluations, CI, CVEs, 4-pillar grid, history |
| `DELETE /api/v1/repos/:owner/:name` | Session + CSRF | Removes repository and cascades snapshots/evaluations |
| `POST /api/v1/sync/run` | Session + CSRF | Triggers manual read-only sync (`202`; `409` running; `423` paused) |
| `POST /api/v1/imports/snapshot` | Bearer token or Session+CSRF | Imports `PortfolioSnapshotImportV1` JSON (`400` invalid schema) |
| `GET /api/v1/standards/rules` | Session | Returns active declarative rules (`schemaVersion: "1.0"`) |
| `GET /api/v1/events/stream` | Session | **[Gate 3]** Live SSE sync progress stream |
