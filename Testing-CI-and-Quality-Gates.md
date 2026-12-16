# Testing, CI, and Quality Gates (4-Pillar)

`AAA-Software-Development-standards-dashboard` enforces automated verification across all four engineering pillars (`Quality`, `Speed`, `Resource`, `Security`) on pull requests and `main` pushes (`f25970aec9f4`). Main branch modifications require PR reviews and passing required status checks via Repository Ruleset `29669827`.

---

## 1. Workflows & Immutable Action Pinning

All GitHub Actions workflows pin third-party actions (`checkout`, `setup-node`, `setup-python`, `upload-artifact`, `docker/*`, `action-gh-release`) to immutable 40-character commit SHAs:

* [`ci.yml`](https://github.com/Robert-Velhorst/AAA-Software-Development-standards-dashboard/blob/main/.github/workflows/ci.yml) (Latest `main` run [`49739503133`](https://github.com/Robert-Velhorst/AAA-Software-Development-standards-dashboard/actions/runs/49739503133) — **Passed**)
  * **Build, Typecheck, Lint & Unit/Integration Tests:** `npm ci`, `npm run build`, strict `tsc -b`, ESLint 9 + Stylelint, Knip dead-code analysis, `dependency-cruiser` layering checks, `node --test test/speed-hygiene.test.mjs`, Vitest (`>= 80%` threshold verified), Vite bundle budget (`<= 250 KB`), `check-licenses` (`691` packages), `check-notices`, `check-sanitization`, `check-doc-links`, `check-features-links`, `check-invariants`, `verify-test-results`, and `standardsctl check-repo --min-score 75`.
  * **Playwright E2E, Axe WCAG 2.2 AA, SQLite Restore & Heap Soak:** Chromium Playwright desktop (`1440x900`) & mobile (`375x812`) flows + `@axe-core/playwright`, clean-room `0001_init.sql` integrity test, `ops/hetzner/scripts/host-profile.sh`, `scripts/verify-sqlite-restore.sh`, `bench:db` (`p95 <= 10 ms`), `soak:heap`, `profile:cpu`, and `grafana/k6` `perf/k6-smoke.js`.
  * **Infra & Docs Quality:** `shellcheck`, `yamllint`, `hadolint`, `actionlint`, `markdownlint-cli2`, and `jscpd`.
  * **Python Gate:** `ruff`, `mypy`, and `pytest --cov=scripts` (`3/3` tests covering `scripts/monthly_version_updater.py`, preserving the ADR-0001 boundary where runtime application code stays 100% Node.js/TypeScript).
* [`security.yml`](https://github.com/Robert-Velhorst/AAA-Software-Development-standards-dashboard/blob/main/.github/workflows/security.yml) (Latest `main` run [`49739503088`](https://github.com/Robert-Velhorst/AAA-Software-Development-standards-dashboard/actions/runs/49739503088) — **Passed**)
  * **SAST, SCA & Secret Hygiene:** `Gitleaks`, `TruffleHog`, `npm audit --omit=dev --audit-level=high`, `OSV-Scanner` (`0` CVEs across `package-lock.json`), `Trivy` filesystem vuln/misconfig scan, and `Semgrep` (`p/typescript --error`).
  * **OWASP ZAP & Nuclei DAST (Synthetic Fastify + Caddy):** Boots containerized `aaa-server` (both demo and fail-closed `AAA_DEMO_MODE=false` instances) behind Caddy 2 proxy, verifies `/api/readyz`, strict security headers, `/metrics` Bearer auth (`401`/`200`), dotfile isolation (`404` on `/.git/config` and `/.env`), auth/CSRF rejection (`401`/`403`), and runs OWASP ZAP Baseline, OWASP ZAP OpenAPI (`3.0.3` scan target derived from `/api/v1/openapi.json` — `FAIL-NEW: 0`, `PASS: 120`), and `projectdiscovery/nuclei` (`0` high/critical findings).
* [`container-publish.yml`](https://github.com/Robert-Velhorst/AAA-Software-Development-standards-dashboard/blob/main/.github/workflows/container-publish.yml) (`main` [`49739503118`](https://github.com/Robert-Velhorst/AAA-Software-Development-standards-dashboard/actions/runs/49739503118) & `v0.1.0` [`49739644915`](https://github.com/Robert-Velhorst/AAA-Software-Development-standards-dashboard/actions/runs/49739644915) — **Passed**)
  * Builds non-root (`UID 10001`) OCI image (~`90.6 MB`), runs `Trivy` CRITICAL container scan, `Dockle` CIS benchmark, `Syft` CycloneDX SBOM generation, runtime `--memory=256m` `/healthz` & `/api/readyz` verification, and pushes `ghcr.io/robert-velhorst/aaa-software-development-standards-dashboard` (`0.1.0`, `latest`, `sha-f25970a`).
* [`release.yml`](https://github.com/Robert-Velhorst/AAA-Software-Development-standards-dashboard/blob/main/.github/workflows/release.yml) (`v0.1.0` [`49739644829`](https://github.com/Robert-Velhorst/AAA-Software-Development-standards-dashboard/actions/runs/49739644829) — **Passed**)
  * Publishes GitHub Releases (`v0.1.0`) with attached `aaa-self-check.sarif` (`standardsctl check-repo --format sarif`) and verified `THIRD_PARTY_NOTICES.md`.
* **CodeQL:** Latest `main` run [`49739501956`](https://github.com/Robert-Velhorst/AAA-Software-Development-standards-dashboard/actions/runs/49739501956) — **Passed** (`0` new alerts introduced on hardening changes).

See [`dev/TEST-RESULTS.md`](https://github.com/Robert-Velhorst/AAA-Software-Development-standards-dashboard/blob/main/dev/TEST-RESULTS.md) for per-revision CI run links and exact coverage/performance measurements.
