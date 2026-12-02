# Configuration and Integrations

`AAA-Software-Development-standards-dashboard` enforces a strict split between **public `Apache-2.0` source control** (containing generic schemas and synthetic fixtures only) and **authenticated self-hosted runtime configuration** stored exclusively on the Hetzner EU host.

## Environment Variables Catalog

The following environment variable names are defined in `docs/MASTER_PLAN.md` and `dev/FEATURES.md` (parsed strictly via `apps/server/src/config/env.ts` once `DIR-02` is implemented). **Never commit actual values or `.env*` files to version control.**

| Variable Name | Mode / Scope | Purpose & Validation Behavior |
| --- | --- | --- |
| `NODE_ENV` | Runtime | Standard Node runtime mode (`production` inside Hetzner container) |
| `AAA_ENV` | Bootstrap (`production` \| `synthetic`) | Controls startup mode: `production` enforces fail-closed security checks; `synthetic` disables outbound GitHub calls and seeds `example-org/*` fixtures |
| `AAA_SESSION_SECRET` | Security (`production` required) | Session signing secret (`>= 32` random bytes); missing or weak secret aborts production startup with exit code `1` |
| `AAA_OPERATOR_PASSWORD_HASH` | Auth (`production` required) | Argon2id/scrypt hash for operator login (or configured OIDC alternative); required for production boot |
| `AAA_TARGETS_PATH` | Inventory (`production` required) | Filesystem path to runtime `targets.yaml` outside git (e.g., `/data/targets.yaml`) |
| `AAA_SNAPSHOT_IMPORT_TOKEN_HASH` | Import API | Hash used for timing-safe verification of `Authorization: Bearer` tokens on `POST /api/v1/imports/snapshot` |
| `AAA_INGESTION_PAUSED` / `INGESTION_PAUSED` | Operations | Emergency kill-switch (`true` pauses all background/manual GitHub sync runs and returns `423` on `POST /api/v1/sync/run` while keeping cached reads online) |
| `AAA_DEMO_MODE` | UI / Sandbox | Enables isolated synthetic open-source demo mode (`example-org/*`) for contributors (`#30`) |
| `GITHUB_TOKEN` | GitHub Collector | Read-only fine-grained PAT (alternative to GitHub App `APP_ID` + `PRIVATE_KEY_PEM`); stored in `/run/secrets/` or `0600` runtime `.env` |
| `APP_ID` | GitHub App Collector | GitHub App identifier when authenticating via installation tokens |
| `PRIVATE_KEY_PEM` | GitHub App Collector | GitHub App private key stored in `/run/secrets/` on Hetzner |

*(Note: Issue `[GAP-01]` also tracks an explicit operator-configured GitHub Enterprise custom host allowlist override for `apps/server/src/github/client.ts`.)*

## Secret Isolation & Public-Repo Sanitization (`DIR-00`)

Because this repository is intentionally **Public (`Apache-2.0`)**, `PROJECT_DIRECTION.md`, `CONTRIBUTING.md`, and `SECURITY.md` enforce strict isolation boundaries:

- **Gitignored Runtime Files:** `.gitignore` (scheduled in `DIR-01`) permanently ignores `.env*`, `*.db`, `*.sqlite*`, `runtime/`, `targets.yaml`, `targets.json`, and `snapshots/`.
- **Host Secret Mounts:** On Hetzner, secrets and `targets.yaml` are injected via `/run/secrets/` or `0600` host files mounted read-only—never persisted in `aaa.sqlite` or logged in Fastify output (structured log redaction strips bearer tokens and credentials before serialization).
- **Automated Leak Prevention:** Planned CI (`[FEAT-HYG-01]`) combines `gitleaks` with custom regex guards blocking private repository identifiers, internal server IPv4 strings, personal emails, or private document links.

## External Integrations & Contracts

### 1. Read-Only GitHub REST & GraphQL Integration

- **SSRF Outbound Allowlist:** The collector HTTP client blocks redirects or target base URLs outside `https://api.github.com` unless an explicit GitHub Enterprise host allowlist is configured in runtime env.
- **Least-Privilege Scope Verification:** Tokens MUST hold read-only permissions only (never `contents:write`, `administration:write`, `packages:write`, or delete scopes). Planned `SEC-05` (`#35`) includes a permission-scope auditor that alerts if an over-privileged write/admin token is detected.
- **Rate-Limit Stewardship:** Uses `User-Agent` headers, conditional `ETag` / `If-None-Match` caching (`304 Not Modified` consumes zero primary quota), GraphQL field batching for ProjectV2, bounded concurrency (`3` workers), and an automatic `60`-minute circuit breaker whenever `X-RateLimit-Remaining <= 150` or two consecutive `403`/`429` secondary limits occur.

### 2. Machine-to-Machine 4-Pillar Snapshot Import (`PortfolioSnapshotImportV1`)

External local audit scripts or CI runners (`portfolio-audit-cli`) submit JSON payloads to `POST /api/v1/imports/snapshot` authenticated via `AAA_SNAPSHOT_IMPORT_TOKEN_HASH` (or operator session + `X-CSRF-Token`). The Zod contract (`packages/schema/src/snapshot.ts`) validates `schema_version: "1.0"`, `source_tool`, `generated_at`, and per-repository `slug`, `worktree_state` (`clean` | `dirty` | `unknown`), and `four_pillar` (`needed_layers: 21`, `confirmed_layers`, `p1_summary`..`p4_summary`, and `cells` key-value map for `p1_*`–`p4_*`).

### 3. Read-Only CLI & Optional MCP Surface (No AI Metering / No Writes)

- **Deterministic Non-AI Scoring:** Compliance evaluation is 100% deterministic rule evaluation (`evaluator.ts`), not LLM scoring (`[P3-3.5]`). There is no BYOK AI provider billing, token metering, or LLM gateway inside `AAA`.
- **Optional Read-Only MCP & CLI (`#28`, `[P4-4.6]`):** If exposed locally behind an authenticated operator token, optional MCP tools are strictly read-only (`get_portfolio_summary()`, `get_repo_compliance(slug)`, `list_failing_rules(severity)`) alongside `standardsctl check-repo` and `standardsctl check-pr`. Zero mutating remote tools exist.
