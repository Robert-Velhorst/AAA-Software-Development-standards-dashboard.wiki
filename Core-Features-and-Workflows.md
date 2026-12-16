# Core Features and Workflows

All `50` active functional capabilities in [`dev/FEATURES.md`](https://github.com/Robert-Velhorst/AAA-Software-Development-standards-dashboard/blob/main/dev/FEATURES.md) are built across backend, frontend, schema, and CLI layers (`47` verified `✅ Werkt`; `3` `🟡 Deels` pending live external VPS / SMTP infrastructure).

---

## 1. Deterministic Standards Catalog & Evaluation (`STD-01`..`STD-08`)

* **Rule Engine (`apps/server/src/eval/engine.ts`):** Evaluates repositories deterministically (`CI-001`..`RDM-001`) using declarative YAML rules (`packages/schema/rules/default-rules.yaml`).
* **Stack-Aware Checks & EOL Ledger:** Tracks runtime versions against the embedded EOL catalog (`apps/server/src/analytics/eolLicenseLedger.ts`) and enforces `Apache-2.0` SPDX license policy checks.
* **Dry-Run Policy Editor (`apps/server/src/analytics/standardsPolicyEditor.ts`):** Lets operators validate custom YAML rule drafts against the active SQLite portfolio before saving.
* **Lifecycle Classifier:** Assigns maturity stages (`S0`–`S9`) and identifies portfolio bottlenecks without invoking any AI models.

---

## 2. Passive Read-Only Telemetry & Imports (`ING-01`..`ING-11`)

* **Five Read-Only GitHub Collectors (`apps/server/src/github/collectors/`):**
  1. `docs.ts`: README, SECURITY, CONTRIBUTING, LICENSE, ADR, `dev/FEATURES.md`, `dev/TEST-RESULTS.md` presence.
  2. `ci.ts`: Rolling `N=20` GitHub Actions pass rate, failure streaks, workflow duration, and `flakeIndex` scoring.
  3. `security.ts`: Dependabot alerts, code scanning (SARIF), secret scanning, and CVE blast-radius mapping.
  4. `deployment.ts`: Hetzner EU compliance markers and unapproved third-party hosting drift detection.
  5. `projectv2.ts`: Paginated read-only GraphQL ProjectV2 item status and unlabeled/unmilestoned issue visibility.
* **ETag `304` Cache & Quarantine (`apps/server/src/sync/runner.ts`):** Bounded batch sync preserves hourly GitHub API quota using conditional HTTP requests, enforces `AAA_RATE_LIMIT_FLOOR`, quarantines per-repo errors without aborting portfolio runs, and honors `AAA_INGESTION_PAUSED`.
* **Snapshot & Spreadsheet Bridges (`apps/server/src/imports/`):** Supports authenticated machine-to-machine `PortfolioSnapshotImportV1` (`POST /api/v1/snapshots/import`) and transactional OOXML `.xlsx`/CSV legacy audit workbook imports with commit/rollback support.

---

## 3. Compliance Waivers, Remediation & Reporting (`GOV-01`, `REM-01`..`REM-05`, `RPT-01`..`RPT-02`)

* **Time-Bounded Waivers (`/api/v1/waivers`):** Supports documented exception rationales, expiration timestamps, and automatic overdue waiver expiration (`expireOverdueWaivers`).
* **Read-Only Copyable Remediation Hints:** Surfaces actionable CLI/config remediation commands directly in the repo drilldown UI — zero automated PRs or commits.
* **Formula-Safe Exports (`/api/v1/export.csv`):** Escapes CSV formula prefixes (`=`, `+`, `-`, `@`, tab, CR) and exports Markdown, JSON, and print-ready executive briefs cleanly.
* **Alerting & Weekly Digest (`apps/server/src/alerts/notifier.ts`):** Evaluates threshold rules (critical CVEs, CI streaks, expiring waivers, stale backups), prevents alert storms via cooldown deduplication, validates webhook targets against SSRF, and signs generic webhooks with HMAC-SHA256. *(Live external SMTP transport verification remains `🟡 Deels` under `#27`.)*

---

## 4. Operator UX, Live SSE & Read-Only MCP (`UIX-01`..`UIX-08`, `MCP`)

* **React 19 Web UI (`apps/web`):** Bilingual **NL / EN** scoreboard featuring KPI cards, interactive `N x M` compliance matrix heatmap, per-repository drilldown with 180-day `TrendSparkline`, 21-layer `PillarGrid`, Command Palette (`Ctrl/Cmd+K`), dark/light high-contrast WCAG 2.2 AA compliance, and a prominent `STALE DATA` freshness banner when ingestion pauses or falls behind.
* **Live SSE Incremental Refresh (`/api/v1/events/stream`):** Broadcasts sync updates cleanly (`flush_interval -1` in Caddy) within configured client limits (`AAA_MAX_SSE_CLIENTS`).
* **Scoped Read-Only MCP (`/mcp`):** Authenticated JSON-RPC 2.0 tools (`portfolio.summary`, `repo.inspect`, `standards.catalog`, etc.) strictly limited to read operations and sanitized against prompt injection.
