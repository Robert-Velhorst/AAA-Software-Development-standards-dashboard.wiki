# Testing, CI and Quality Gates

This page summarizes the verified test baseline recorded in `dev/TEST-RESULTS.md` alongside the comprehensive 4-Pillar CI/CD and quality-gate pipeline planned across `DIR-01`, `DIR-07`, `DIR-08`, `[EPIC-CI]`, `[EPIC-P1]`, and `[EPIC-P4]`.

## Current Verified Test Baseline (`dev/TEST-RESULTS.md`)

At the latest audited revision (`3762c4972faf`, evidence recorded `2026-11-20`), `dev/TEST-RESULTS.md` confirms:

- **GitHub Actions History:** Zero workflow runs (`No CI`; `.github/workflows/` does not yet contain `ci.yml` or `container-publish.yml`).
- **Executable Test Suites:** Zero executable test entry points exist in the repository (`0` LOC, `0%` code coverage, `0/21` 4-Pillar layers confirmed).
- **Checks Passed Today:** Documentation-level verification only — relative links to tracked paths, Markdown checklist syntax in `dev/FEATURES.md`, and cross-references from `README.md`.
- **Existing Automation:** `.github/dependabot.yml` is configured for weekly `github-actions` updates, and `.github/pull_request_template.md` enforces manual verification reporting on PRs.

## Planned Test Suites & Verification Commands (`DIR-01` – `DIR-08`)

Once the TypeScript monorepo (`packages/schema`, `apps/server`, `apps/web`) is scaffolded, quality gates execute exclusively against **100% synthetic fixtures (`example-org/*`)** and a local mock GitHub server:

| Suite / Gate | Tooling & Target Scope | Acceptance Threshold |
| --- | --- | --- |
| **Unit & Contract Tests** | `Vitest` (`apps/server/tests/*`, `packages/schema`) | `>= 80%` statement coverage on scoring/ingestion core (`[CI-05]`); Zod schema validation; deterministic evaluator scores (`#85`) |
| **Migration Roundtrip** | `0001_init.sql` clean-room test (`[P1-1.4]`) | Applies cleanly inside transaction on fresh SQLite WAL DB with foreign keys enabled |
| **API & Collector Integration** | `Vitest` + local mock GitHub HTTP/GraphQL server | Verifies `ETag` `304`, rate-limit circuit breaker (`<= 150`), `403` `insufficient_scope`, `vercel.json` drift, `401`/`403` fail-closed auth & CSRF, `5/15m` login lockout, and `PortfolioSnapshotImportV1` `400`/`401` rejections |
| **E2E & Accessibility** | `Playwright` + `@axe-core/playwright` (`apps/web/e2e/*`) | Runs in `AAA_ENV=synthetic` at `1440x900` & `375x812`; zero console errors; zero WCAG 2.2 AA critical/serious violations (`#10`, `#43`) |
| **Bundle & Latency Gates** | `Vite` build + `perf.bench.ts` + `k6` + Lighthouse CI | Initial JS bundle `<= 250 KB` gzipped (`[CI-05]`); Gate 3 (`#11`) `p95 <= 10ms` SQLite read query over `100` repos × `180` snapshots (`18,000` rows); `<= 256 MB` RAM soak (`[P3-3.3]`) |

## Planned 4-Pillar Self-Verification CI Pipeline

Issues `#42`, `[EPIC-CI]`, `[EPIC-P1]`, `[EPIC-P4]`, and `docs/MASTER_PLAN.md` Section 5.5 define `.github/workflows/ci.yml` and `.github/workflows/container-publish.yml` structured around the 4-Pillar model:

1. **Pillar 1 — Code Quality, Static Analysis & Docs Hygiene (`[EPIC-P1]`):**
   - TypeScript workspaces: `eslint` (ESLint 9), `tsc --noEmit`, `prettier --check`, `stylelint`, `knip` (dead code), `jscpd`, `dependency-cruiser`.
   - Config & Docs: `actionlint`, `hadolint`, `yamllint`, `shellcheck`, `typos`, `markdownlint`, `lychee`, SQL migration linter, and `dev/FEATURES.md` cross-reference CI gate (`[GAP-02]`).
   - Stack boundary locks: zero `.go` files (`[P1-1.1]`) and zero Python source files (`[P1-1.3]`) unless explicitly revised in ADR-0001.
2. **Pillar 2 — Performance & Load (`[EPIC-SPEED]`):**
   - `perf.bench.ts` (`EXPLAIN QUERY PLAN` + sub-10ms verification), `k6` API load tests, `web-vitals` / Lighthouse CI, `source-map-explorer`, and OpenTelemetry/flamegraph profiling (`#98`–`#100`).
3. **Pillar 3 — Resource & Observability (`[EPIC-RESOURCE]`):**
   - Multi-stage Docker image size audit (`dive`), container `cgroup` `docker stats` (`<= 256 MB` RAM), Node 22 heap-snapshot leak soak harness, `/api/healthz` & `/metrics` smoke checks, and deterministic non-AI scoring lock (`[P3-3.5]`).
4. **Pillar 4 — Security, Sanitization & Licenses (`[EPIC-P4]`):**
   - `gitleaks` secret scan + automated `DIR-00` public-repo regex sanitization guard (`[FEAT-HYG-01]`).
   - `Semgrep` SAST (SARIF reporting), `OSV-Scanner`, `npm audit --audit-level=high`, `Trivy` filesystem & OCI container scans, `Dockle` CIS benchmark, `Syft` CycloneDX/SPDX SBOM generation, `license-checker` Apache-2.0 compatibility gate, and OWASP ZAP / Nuclei DAST against synthetic Caddy + Fastify (`#113`–`#119`).

## `local-ci` Parity & Evidence Discipline

Per `CONTRIBUTING.md` and `dev/TEST-RESULTS.md`, contributors must list exact commands and results in pull requests using `.github/pull_request_template.md`, and `[CI-05]` (`#88`) enforces keeping `dev/TEST-RESULTS.md` synchronized with CI revision SHA evidence rather than assuming unverified passes.
