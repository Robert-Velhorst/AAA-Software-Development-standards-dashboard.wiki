# Configuration and Integrations

All runtime settings are validated strictly at startup by `loadAppEnv` in `apps/server/src/config/env.ts` using Zod 4. Invalid or incomplete production configurations fail closed before opening HTTP listeners or SQLite handles.

---

## Environment Variables (`AppEnv`)

| Variable | Default | Description |
| --- | --- | --- |
| `NODE_ENV` | `development` | `development` \| `test` \| `production` |
| `AAA_ENV` | `synthetic` | `synthetic` \| `test` \| `production` |
| `AAA_DEMO_MODE` | `false` | Seeds synthetic portfolio and unlocks demo read session (strictly blocked in `production`) |
| `AAA_HOST` / `AAA_PORT` | `127.0.0.1` / `8080` | Bind interface and HTTP port inside `aaa_internal` Docker network |
| `AAA_DB_PATH` | `./.local-dev/aaa.sqlite` | Path to SQLite WAL database (use `/data/aaa.sqlite` in container) |
| `AAA_TARGETS_PATH` | `undefined` | Path to repository inventory YAML/JSON (`targets.yaml`); mandatory in `production` |
| `AAA_SESSION_SECRET` | dev fallback (non-prod only) | **Min 32 UTF-8 bytes** required in `production` for cookie signing |
| `AAA_OPERATOR_USERNAME` | `operator` | Operator login username |
| `AAA_OPERATOR_PASSWORD_HASH` | `undefined` | Argon2id (`$argon2id$...`) or Scrypt (`scrypt$...`) hash; mandatory in `production` |
| `AAA_SNAPSHOT_IMPORT_TOKEN_HASH` | `undefined` | SHA-256 hex digest of Bearer token accepted by `POST /api/v1/snapshots/import` |
| `AAA_MCP_TOKEN_HASH` | `undefined` | SHA-256 hex digest of Bearer token accepted by read-only `POST /mcp` |
| `AAA_METRICS_TOKEN` | `undefined` | Bearer token for `GET /metrics` (mandatory when `AAA_ENV=production`) |
| `AAA_GITHUB_WEBHOOK_SECRET` | `undefined` | HMAC-SHA256 secret verifying `POST /api/v1/webhooks/github` signatures |
| `GITHUB_TOKEN` / `GITHUB_TOKEN_FILE` | `undefined` | Strictly read-only GitHub PAT or App installation token (audited on use; write scopes warn) |
| `GITHUB_API_BASE_URL` | `https://api.github.com` | Upstream GitHub REST/GraphQL base URL (must match `AAA_ALLOWED_GITHUB_HOSTS`) |
| `AAA_ALLOWED_GITHUB_HOSTS` | `api.github.com` | Comma-separated HTTPS host allowlist preventing SSRF redirects |
| `AAA_INGESTION_PAUSED` | `false` | Kill-switch halting upstream polling while keeping scoreboard readable |
| `AAA_RATE_LIMIT_FLOOR` | `150` | Minimum remaining GitHub quota threshold before circuit-breaking non-critical syncs |
| `AAA_MAX_SSE_CLIENTS` | `50` | Bounded concurrent Server-Sent Events connections (`1..1000`) |
| `AAA_COOKIE_SECURE` | `AAA_ENV=production` | Controls `Secure` flag on `aaa_session` cookie |
| `AAA_BACKUP_STATUS_PATH` | `undefined` | JSON heartbeat path produced by `ops/hetzner/backup.sh` (`backupStatusCollector.ts`) |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | `undefined` | Optional OpenTelemetry span export endpoint |

---

## Repository Target Manifest (`targets.example.yaml`)

Define monitored repositories declaratively in `/opt/aaa/config/targets.yaml` (mounted read-only in Docker Compose):

```yaml
version: "1.0"
repositories:
  - slug: example-org/web-starter
    visibility: public
    category: web
    expected_hosting: hetzner
    project_v2_number: 1
```

Changes can be hot-reloaded by an authenticated operator via `POST /api/v1/targets/reload` or inspected via `aaa-cli`.

---

## Least-Privilege GitHub Permissions

The GitHub collector (`apps/server/src/github/auth.ts` and `client.ts`) audits token headers (`X-OAuth-Scopes`) and accepts strictly read-only scopes:

* `metadata: read`
* `contents: read`
* `actions: read`
* `security_events` / Dependabot alerts: `read`
* Read-only `ProjectV2` GraphQL queries (`organization` / `user` `projectV2`)

Supplying write-capable scopes triggers compliance warning findings (`SEC-05`), while client code itself never issues GitHub write mutations.

---

## Machine-to-Machine Integrations

* **21-Layer Snapshot Import (`POST /api/v1/snapshots/import`):** External CI pipelines push `PortfolioSnapshotImportV1` payloads using `Authorization: Bearer <token>` verified via constant-time `sha256Hex` + `timingSafeEqualHex` comparison against `AAA_SNAPSHOT_IMPORT_TOKEN_HASH`.
* **Prometheus Metrics (`GET /metrics`):** Emits `aaa_http_requests_total`, `aaa_http_request_duration_seconds`, `aaa_sync_runs_total`, `aaa_active_sse_clients`, `aaa_portfolio_mean_score`, `aaa_github_rate_limit_remaining`, plus Node.js process gauges (`aaa_` prefix) with bounded label cardinality.
* **Read-Only MCP (`POST /mcp`):** Verified via `AAA_MCP_TOKEN_HASH` for AI assistants querying compliance summaries safely without write access.
