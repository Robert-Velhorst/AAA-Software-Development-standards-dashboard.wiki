# Getting Started

This guide covers running `AAA-Software-Development-standards-dashboard` locally in **zero-network synthetic mode**, executing the `standardsctl` and `aaa-cli` tools, and pulling the published Hetzner container image.

---

## Prerequisites

* **Node.js `22.24.0` LTS** (and npm) — matching `docs/adr/0001-runtime-stack.md`
* **SQLite3** CLI (optional; used for offline schema checks and `.backup`/restore scripts)
* **Docker** (optional; for container/Compose verification or pulling from GHCR)

---

## 1. Local Synthetic Mode (Zero Credentials Required)

Synthetic mode seeds a local SQLite WAL database (`./.local-dev/aaa.sqlite`) with **25 synthetic `example-org/*` repositories** and **180 days** of historical snapshots without making any outbound network calls.

```bash
git clone https://github.com/Robert-Velhorst/AAA-Software-Development-standards-dashboard.git
cd AAA-Software-Development-standards-dashboard

npm ci
npm run build
npm run dev:synthetic
```

Once started:

* **Web UI:** [http://127.0.0.1:8080](http://127.0.0.1:8080) (EN / NL language toggle, `Ctrl/Cmd+K` Command Palette)
* **Liveness & Readiness Probes:** `/healthz`, `/api/healthz`, `/readyz`, `/api/readyz`
* **API Portfolio Feed:** `/api/v1/portfolio`
* **OpenAPI 3.1.0 Spec:** `/api/v1/openapi.json`

> [!NOTE]
> Synthetic demo mode (`AAA_DEMO_MODE=true`) is explicitly blocked at boot if `NODE_ENV=production` or `AAA_ENV=production` (`Fail-closed boot error` in `apps/server/src/config/env.ts`).

---

## 2. Running Local CLI Tools

### `standardsctl` (Repository Compliance Gate & Exports)

Check any local repository checkout against the deterministic standards catalog:

```bash
# Terminal summary (Markdown)
node packages/cli/dist/standardsctl.js check-repo --path . --format markdown --min-score 75

# PR diff / GitHub Code Scanning SARIF output
node packages/cli/dist/standardsctl.js check-pr --path . --format sarif > standards.sarif

# Inspect stage gates or portfolio exports
node packages/cli/dist/standardsctl.js gates --path .
```

### `aaa-cli` (Seed, One-Shot Sync & Snapshot Import)

```bash
# Populate synthetic SQLite WAL store
npm run seed:synthetic

# Execute one-shot deterministic sync (--synthetic offline or configured targets.yaml)
npm run sync:once -- --synthetic

# Import a 21-layer PortfolioSnapshotImportV1 JSON document
npm run import:snapshot -- --file path/to/snapshot.json
```

---

## 3. Running Tests & Quality Checks Locally

```bash
npm run typecheck
npm run lint
npm run knip
npm run depcruise
node --test test/speed-hygiene.test.mjs
npm run test:coverage
npm run check:sanitization
npm run check:invariants
```

For browser accessibility & E2E verification (`apps/web/e2e/dashboard.spec.ts`):

```bash
npx playwright install chromium
npm run test:e2e
```
