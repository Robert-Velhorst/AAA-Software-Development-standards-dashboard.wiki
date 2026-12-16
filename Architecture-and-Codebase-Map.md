# Architecture and Codebase Map

`AAA-Software-Development-standards-dashboard` is structured as an npm workspaces TypeScript monorepo adhering strictly to [`docs/adr/0001-runtime-stack.md`](https://github.com/Robert-Velhorst/AAA-Software-Development-standards-dashboard/blob/main/docs/adr/0001-runtime-stack.md).

---

## Technology Stack (`ADR-0001`)

| Layer | Technology | Boundary / Purpose |
| --- | --- | --- |
| **Runtime** | Node.js `22` LTS (`22.24.0`) | No `.go` services (`check-invariants.mjs` enforces zero `.go` files) and zero LLM SDKs |
| **Backend API** | Fastify `5` + Helmet + Cookie + Multipart + Static | Fail-closed auth, CSRF protection, SSE stream, OpenAPI 3.1.0, Prometheus `/metrics` |
| **Persistence** | SQLite WAL (`better-sqlite3`) | Atomic migrations (`schema_migrations` SHA-256 verification), covering indexes, online `.backup` |
| **Validation** | Zod `4` (`packages/schema`) | Runtime API schemas, YAML rules catalog, secret redaction, formula-safe CSV export |
| **Frontend UI** | React `19` + Vite `6` + TypeScript strict | Single static SPA served by Fastify, `<= 250 KB` initial gzipped JS budget, WCAG 2.2 AA |
| **Edge Proxy** | Caddy `2` (`caddy:2.9.1-alpine`) | Automatic TLS 1.3 + HTTP/3 QUIC, `zstd`/`gzip`, HSTS/CSP headers, `/metrics` isolation |

---

## Repository Structure

```text
.
├── apps/
│   ├── server/
│   │   ├── src/
│   │   │   ├── alerts/        # Alert rule evaluation, cooldown deduplication & SSRF-guarded webhooks
│   │   │   ├── analytics/     # Policy editor, backup monitor, 3-way reconciler, weekly digest, topology DAG
│   │   │   ├── auth/          # Argon2id / scrypt hashing, HttpOnly cookie sessions, CSRF & login lockout
│   │   │   ├── config/        # Fail-closed env validation (env.ts) & targets.yaml loader (targets.ts)
│   │   │   ├── db/            # better-sqlite3 WAL setup & versioned SHA-256 migrations (0001_init.sql)
│   │   │   ├── eval/          # Deterministic standards evaluator (CI-001..RDM-001)
│   │   │   ├── events/        # Bounded Server-Sent Events (SSE) hub
│   │   │   ├── exports/       # RFC 4180 formula-safe CSV, JSON, Markdown & print packs
│   │   │   ├── github/        # Read-only GET/GraphQL client, ETag 304 cache, SSRF host allowlist & collectors
│   │   │   ├── imports/       # OOXML (.xlsx/.csv) parser & PortfolioSnapshotImportV1 ingestion
│   │   │   ├── mcp/           # Scoped read-only Model Context Protocol JSON-RPC 2.0 endpoint (/mcp)
│   │   │   ├── plugins/       # Helmet CSP, error redaction & fail-closed requireOperator middleware
│   │   │   ├── routes/        # auth, health/readyz/metrics/openapi, portfolio, repo, sync, waivers, analytics
│   │   │   ├── scripts/       # V8 heap-soak & CPU profiling harnesses
│   │   │   ├── sync/          # Fault-quarantined batch sync orchestrator with OTel spans
│   │   │   └── telemetry/     # Prometheus registry (prom-client), runtime self-telemetry & OpenTelemetry
│   │   └── tests/             # Unit, integration (with mock GitHub HTTP/GraphQL server) & WAL benchmarks
│   └── web/
│       ├── e2e/               # Playwright E2E + @axe-core/playwright WCAG 2.2 AA specs
│       ├── src/               # React 19 UI (DashboardPage, RepoDetailPage, StandardsPage, LoginPage, i18n)
│       └── tests/             # Vitest component & localization unit specs
├── packages/
│   ├── schema/                # Shared Zod 4 schemas, default-rules.yaml, redaction & 25-repo synthetic generator
│   └── cli/                   # aaa-cli & standardsctl CLIs + local repository scanner
├── deploy/hetzner/            # Caddyfile.hetzner edge template validated by test/speed-hygiene.test.mjs
├── ops/hetzner/               # Production non-root Dockerfile, compose.hetzner.yml, Caddyfile, backup.sh, systemd & Grafana/Prometheus
├── docs/                      # MASTER_PLAN.md, ADR-0001, SPEED_STANDARDS_2026.md, HETZNER_DEPLOY.md, RELEASE_CHECKLIST.md & GitHub Pages
├── perf/                      # k6 smoke/load test script (perf/k6-smoke.js)
├── scripts/                   # Repo hygiene, license/notice generation, invariant & SQLite restore verification
└── dev/                       # FEATURES.md (59 rows) & TEST-RESULTS.md
```

---

## Security & Privacy Invariants

1. **Zero GitHub Write Operations (`check-invariants.mjs`):** All GitHub API traffic in `apps/server/src/github/client.ts` is strictly `GET` (REST) and read-only `POST /graphql` queries. Write methods and coding-agent runners are disallowed by automated tests and invariant scripts.
2. **Fail-Closed Boot (`loadAppEnv`):** When `AAA_ENV=production` or `NODE_ENV=production`, startup aborts immediately if `AAA_DEMO_MODE=true`, `AAA_SESSION_SECRET < 32 bytes`, `AAA_OPERATOR_PASSWORD_HASH` is absent, `AAA_TARGETS_PATH` is unset, or UID equals `0`.
3. **SSRF Host Allowlisting:** GitHub collection validates hostnames against `api.github.com` plus explicit opt-in `AAA_ALLOWED_GITHUB_HOSTS` while blocking redirects to unauthorized hosts. Outbound webhooks validate targets via `assertSafeWebhookTarget` blocking loopback (`127.0.0.1`, `::1`, `localhost`), RFC1918 private networks, link-local metadata IPs (`169.254.0.0/16`), and unique-local IPv6 addresses.
4. **CSRF & Session Hardening:** Operator sessions use `HttpOnly`, `SameSite=Strict`, Scrypt/Argon2id credential verification, rate-limited login lockout (`LoginRateLimiter`), and mandatory `X-CSRF-Token` headers on all state-changing `POST`/`PUT`/`PATCH`/`DELETE` routes.
