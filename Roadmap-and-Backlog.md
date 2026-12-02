# Roadmap and Backlog

Work in `AAA-Software-Development-standards-dashboard` is tracked in GitHub Issues and GitHub Project `Robert-Velhorst#46`. As of the dossier snapshot, there are **`105` open live issues**, organized into **`9` Epics** across **4 Delivery Milestones** (`60+ M1`–`M4`), alongside detailed feature issues (`#5`–`#55`) and gap-closure tasks (`#56`–`#60`, `#129`–`#130`).

## Milestones and Epics (`Robert-Velhorst#46`)

| Milestone | Epics | Primary Scope |
| --- | --- | --- |
| **60+ M1 — Core Features & Architecture Completeness** | `[EPIC-CORE]` (`#61`, P0), `[EPIC-ROADMAP]` (`#63`, P1) | Monorepo scaffold (`Node 22 + Fastify 5 + SQLite WAL + React 19`), ADR-0001, fail-closed auth, 5 read-only GitHub collectors, deterministic evaluator, `PortfolioSnapshotImportV1`, UI matrix/drilldown, `[GAP-01]` (`aaa-cli`), `[GAP-02]` (`FEATURES.md` CI sync) |
| **60+ M2 — Verified HEAD CI & Speed Sweep** | `[EPIC-CI]` (`#62`, P0), `[EPIC-SPEED]` (`#64`, P1) | GitHub Actions monorepo CI (`>= 80%` Vitest coverage, `<= 250 KB` Vite cap), `container-publish.yml`, Playwright WCAG 2.2 AA, Gate 3 SSE/SWR (`#11`), sub-10ms SQLite `perf.bench.ts`, `k6`, Caddy HTTP/3 QUIC |
| **60+ M3 — 4-Pillar Checker Suite & Resource Sweep** | `[EPIC-P1]` (`#66`, P1), `[EPIC-P4]` (`#67`, P0), `[EPIC-RESOURCE]` (`#65`, P2) | ESLint/tsc/knip/SQL/actionlint/hadolint gates, `<= 256 MB` RAM cap & Prometheus `/metrics`, Semgrep SAST, `DIR-00` sanitization (`#56`), Trivy/Dockle/OSV/Syft SBOM, OWASP ZAP/Nuclei DAST, Apache-2.0 SPDX license gate |
| **60+ M4 — Live E2E Verification, Hetzner Cutover & 13/13 Hygiene** | `[EPIC-LIVE]` (`#68`, P1), `[EPIC-HYG]` (`#69`, P2) | Live sandbox GitHub `ETag` `304` ingestion (`#120`), live `PortfolioSnapshotImportV1` + ProjectV2 roundtrip (`#121`), Hetzner EU Caddy TLS cutover (`#122`), encrypted `sqlite3 .backup` restore drill (`#123`), expanded `README.md` (`#124`), `v0.1.0` SemVer release (`#125`), GHCR/npm artifacts (`#126`), 1-branch `main` pruning (`#127`) |

*(Legacy feature issues `#43`–`#55` also span Product 1–6 themes such as `standardsctl check-pr`, supply-chain EOL ledger, 3-way docs-drift reconciliation, agent-config hygiene auditing, fleet dependency DAGs, weekly Fleet Delta Digest, and command palette UX.)*

## Sequenced Implementation Directives (`DIR-00` – `DIR-08`)

`docs/MASTER_PLAN.md` Section 6.2 enforces strict sequential execution to avoid premature optimization on a `0`-LOC codebase:

1. **`DIR-00` (`[FEAT-HYG-01]` / `#56`):** Label legacy issues `#5`–`#11`, enforce `DIR-00` public-repo sanitization via `gitleaks` + regex CI checks, and enable `main` branch protection.
2. **`DIR-01` (`#5 [S0-01]`):** Ratify `docs/adr/0001-runtime-stack.md`, expand `README.md`, scaffold npm workspaces + `packages/schema`, and land baseline CI.
3. **`DIR-02` (`#6 [S1-01]`):** Implement fail-closed env bootstrap, `0001_init.sql` SQLite WAL schema, Argon2id/CSRF auth, security headers, and runtime `targets.yaml` isolation.
4. **`DIR-03` (`#7 [S3-01]`, `#57`):** Build read-only GitHub REST/GraphQL client (`ETag`, `<= 150` circuit breaker, SSRF allowlist), 5 collectors, deterministic evaluator, and fault-quarantined sync runner.
5. **`DIR-04` (`#37`):** Implement `POST /api/v1/imports/snapshot` (`PortfolioSnapshotImportV1`) and CLI batch importer.
6. **`DIR-05` (`#8 [S5-01]`, `#58`, `#59`):** Build React 19 portfolio KPI strip, `Red/Amber/Green` matrix, `/repos/:slug` drilldown, 21-layer `PillarGrid`, and copyable passive remediation hints.
7. **`DIR-06` (`#9 [S7-01]`, `#40`, `#41`):** Package non-root Docker image, `compose.hetzner.yml`, `Caddyfile`, `backup.sh`, Prometheus `/metrics`, and `docs/HETZNER_DEPLOY.md`.
8. **`DIR-07` (`#10 [S8-01]`):** Verify full synthetic flows with Playwright E2E and `@axe-core/playwright` WCAG 2.2 AA gates.
9. **`DIR-08` (`#11 [SPEED-01]`, `#60` — Gate 3 Only):** Activated **strictly after `DIR-01`–`DIR-07` pass**; adds `/api/v1/events/stream` SSE push, client SWR refresh, sub-10ms `perf.bench.ts` verification, and HTTP/3 QUIC verification.

## Gap Closures & Locked Non-Goals (`2026-11-25`)

- **Recent Gap Closures:** `[GAP-01]` (`#129`) adds `aaa-cli` (`sync:once`, `dev:synthetic`) and GHE custom host allowlist support; `[GAP-02]` (`#130`) syncs `dev/FEATURES.md` references to `#56`–`#60` and enforces a feature-link CI gate.
- **Explicit Non-Goals & Superseded Issues:** Per `PROJECT_DIRECTION.md`, issues **`#24`** (automated issue creation), **`#46`** (agent launch-readiness scoring), **`#47`** (agent execution queue), **`#52`** (sprint/effort/token forecasting), and **`#53`** (PR blueprint automation) were **closed as superseded on `2026-11-25`**. `AAA` remains permanently bounded as a **100% passive read-only compliance scoreboard** with zero GitHub write permissions, zero coding-agent orchestration, zero commercial SaaS billing, and zero serverless/Vercel production hosting.
