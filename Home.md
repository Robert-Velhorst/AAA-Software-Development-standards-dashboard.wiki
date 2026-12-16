# AAA Software Development Standards Dashboard

Welcome to the documentation wiki for **`AAA-Software-Development-standards-dashboard`** — an open-source (`Apache-2.0`), **100% passive, read-only** software engineering compliance scoreboard designed for self-hosted operation on **Hetzner EU**.

> [!IMPORTANT]
> **Locked Architectural Boundaries (`PROJECT_DIRECTION.md` & `docs/adr/0001-runtime-stack.md`):**
> - **100% Passive Read-Only Telemetry:** Zero GitHub write scopes, zero automated issue/PR creation, zero coding-agent orchestration.
> - **Deterministic & LLM-Free:** Compliance evaluation (`CI-001`..`RDM-001`) runs deterministically without external AI/LLM dependencies.
> - **Public Privacy Hygiene (`DIR-00`):** Repository, CI tests, fixtures, docs, and GitHub Pages strictly use synthetic `example-org/*` portfolio data with zero private repository names, server IPs, Drive links, or personal emails.
> - **Self-Hosted Hetzner EU Only:** Runs as an unprivileged `UID 10001` container (`Node.js 22 + Fastify 5 + SQLite WAL + React 19`) behind **Caddy 2** TLS/HTTP3 proxy (`DEPLOYMENT_TARGET.md`).

---

## Current Verification & Delivery Status

* **Application Codebase:** Complete TypeScript npm workspaces monorepo (`packages/schema`, `packages/cli`, `apps/server`, `apps/web`, `ops/hetzner`, `deploy/hetzner`, `scripts`).
* **Feature Matrix ([`dev/FEATURES.md`](https://github.com/Robert-Velhorst/AAA-Software-Development-standards-dashboard/blob/main/dev/FEATURES.md)):** **`47`** features implemented & verified (`✅ Werkt`), **`3`** partial awaiting external runtime/SMTP integration (`🟡 Deels`: `#9`, `#27`, `#41`), **`0`** unbuilt (`⬜`), **`9`** intentionally non-automated (`⛔`).
* **Public Pages & Container Artifacts:** Live landing site at [GitHub Pages](https://robert-velhorst.github.io/AAA-Software-Development-standards-dashboard/) and multi-arch non-root OCI image at `ghcr.io/robert-velhorst/aaa-software-development-standards-dashboard:latest` (~90.6 MB compressed/runtime footprint, `< 256 MB` RAM tested).
* **Open Live Staging Milestones (`#68` `[EPIC-LIVE]`):** External sandbox/production verification on real Hetzner EU infrastructure and live GitHub App/PAT tokens (`#120` `[LIVE-01]`, `#121` `[LIVE-02]`, `#122` `[LIVE-03]`, `#123` `[LIVE-04]`) remain transparently tracked until live deployment credentials are attached.

---

## Navigation

| Page | Purpose |
| --- | --- |
| [[Getting-Started]] | Local zero-network synthetic quickstart (`25` `example-org/*` repos, `180` days history) & `standardsctl` CLI |
| [[Architecture-and-Codebase-Map]] | Monorepo layout, SQLite WAL schema, Fail-Closed Auth, SSRF guards & ADR-0001 stack |
| [[Core-Features-and-Workflows]] | Deterministic evaluator, N x M matrix, ProjectV2 sync, waivers, `xlsx`/JSON import & read-only MCP |
| [[Configuration-and-Integrations]] | Environment variables, `targets.yaml`, GitHub App/PAT scopes, webhooks, alerts & Prometheus `/metrics` |
| [[Deployment-and-Operations]] | Hetzner EU Docker Compose, Caddy 2 TLS/HTTP3 proxy, `sqlite3 .backup` + `zstd` + `age` & rollback |
| [[Testing-CI-and-Quality-Gates]] | 4-Pillar CI workflows, Vitest coverage, Playwright + `@axe-core` WCAG 2.2 AA, `k6`, SAST/SCA/DAST |
| [[Roadmap-and-Backlog]] | Delivery status across Epics, GitHub Project #46 & remaining live staging verification |
