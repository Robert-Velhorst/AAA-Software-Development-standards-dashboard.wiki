# Deployment and Operations

Deployment architecture for `AAA-Software-Development-standards-dashboard` is governed by `DEPLOYMENT_TARGET.md` and `PROJECT_DIRECTION.md`, which mandate self-hosted **Hetzner EU** infrastructure and permanently prohibit unapproved serverless or public-tunnel production hosting.

## Hosting Policy (`DEPLOYMENT_TARGET.md`)

- **Approved Production Target:** Self-hosted **Hetzner EU** VPS running containerized `Node.js 22 + Fastify 5 + SQLite WAL` behind a `Caddy 2` reverse proxy with authenticated operator access.
- **Prohibited Production Platforms:** Vercel (explicitly removed in PR `#3`, commit `084a164`), unapproved serverless hosting, and public-tunnel services (`HET-03`) are banned for production deployments.
- **Cutover Gate:** Per `DEPLOYMENT_TARGET.md`, no migration or cutover may be claimed until running service health, data migrations, DNS/TLS, secrets, security controls, monitoring, verified backups, and rollback paths are documented (`docs/HETZNER_DEPLOY.md`, `DIR-06`) and tested live (`[LIVE-03]`, `[LIVE-04]`).

## Target Hetzner Container & Proxy Topology (`ops/hetzner/`)

All deployment artifacts below are planned in `docs/MASTER_PLAN.md` Section 5.5 (`#9 [S7-01]`, `#40`, `#41`, `DIR-06`):

| Artifact | Purpose & Hardening Controls |
| --- | --- |
| `ops/hetzner/Dockerfile` | Multi-stage build (`node:22-alpine`): Stage 1 compiles TypeScript workspaces and Vite bundle; Stage 2 runs minimal production runtime as non-root `node` UID `10001` (`NODE_ENV=production`, zero devDependencies, `HEALTHCHECK` polling `127.0.0.1:8080/api/healthz`) |
| `ops/hetzner/compose.hetzner.yml` | Runs `aaa` app container on an isolated private Docker bridge network; exposes only `Caddy 2` on host ports `80/443` (TCP + UDP for HTTP/3 QUIC); mounts persistent `/data` volume (`aaa.sqlite`) and read-only `targets.yaml` |
| `ops/hetzner/Caddyfile` | Terminates automatic Let's Encrypt TLS, enables HTTP/3 QUIC and gzip/zstd/Brotli compression, enforces HSTS (`max-age=31536000`), strict CSP (`default-src 'self'; frame-ancestors 'none'`), and `X-Content-Type-Options: nosniff` |
| `ops/hetzner/targets.example.yaml` | Synthetic template demonstrating target repository definitions without exposing private inventories |

## Resource Footprint & SQLite Operations (`[RES-01]`, `#41`)

- **Memory Budget:** Bounded to `<= 256 MB` steady-state container RAM (`[RES-01]`, `[P3-3.2]`) on an entry-level or shared Hetzner EU node, avoiding external PostgreSQL or Redis memory overhead.
- **SQLite WAL Maintenance & Retention:**
  - Embedded `SQLite 3` operates in `WAL` mode (`busy_timeout = 5000`).
  - Automated retention vacuums prune raw `sync_runs` and `audit_events` older than `180` days; expired `operator_sessions` rows are purged hourly.
  - Deleting a repository from runtime `targets.yaml` and calling `DELETE /api/v1/repos/:owner/:name` atomically cascades removal across `repo_snapshots`, `rule_evaluations`, `ci_workflow_runs`, `security_advisories`, `four_pillar_audits`, and `project_v2_items`.

## Backup, Integrity & Restore Runbook (`ops/hetzner/backup.sh`)

Planned nightly backup automation (`systemd` timer or container cron, `#41` / `[LIVE-04]`):

1. **Consistent Online Snapshot:** Executes `sqlite3 /data/aaa.sqlite ".backup '/backups/aaa-$(date -u +%F).sqlite'"` so concurrent WAL reads/writes do not corrupt the backup.
2. **Integrity Verification:** Runs `PRAGMA integrity_check;` against the snapshot copy before upload.
3. **Compression & Off-Box Encryption:** Compresses with `zstd` and encrypts via `age` or `restic` to off-box storage.
4. **Retention Pruning:** Retains `14` days of local backups and `30` days of remote encrypted backups.
5. **Restore Drill (`[LIVE-04]`):** Periodically restores the encrypted backup into an isolated clean container and verifies table counts and checksums before declaring cutover readiness.

## Observability & Operator Incident Controls

- **Health & Metrics Endpoints:**
  - `GET /api/healthz` — Unauthenticated liveness probe returning `{"status":"ok","db":"ok"}` with zero version or inventory leakage.
  - `GET /metrics` — Protected (internal Docker network or auth token) Prometheus scrape endpoint (`[P3-3.4]`, `#40`) exporting sync duration, repository counts by tier (`green`/`amber`/`red`), remaining GitHub rate-limit quota, and HTTP latency histograms, paired with Grafana SLO dashboards and alert rules.
- **Staleness Transparency (`STALE DATA`):** Whenever any repository's `last_synced_at` exceeds `2x` the configured sync interval (e.g., `> 2h`), the UI displays a high-visibility `STALE DATA` warning banner so operators are never misled by outdated green badges.
- **Emergency Ingestion Kill-Switch:** Setting `AAA_INGESTION_PAUSED=true` (or toggling `"Pause Background Sync"` in the UI) halts all GitHub polling immediately while keeping authenticated dashboard reads operational.
