# Roadmap and Backlog

Tracking covers GitHub Repository Issues, [GitHub Project #46](https://github.com/users/Robert-Velhorst/projects/46), [`dev/FEATURES.md`](https://github.com/Robert-Velhorst/AAA-Software-Development-standards-dashboard/blob/main/dev/FEATURES.md), and the release milestone [`v0.1.0`](https://github.com/Robert-Velhorst/AAA-Software-Development-standards-dashboard/releases/tag/v0.1.0).

---

## Release Milestone: `v0.1.0`

* **Git Tag & Release:** [`v0.1.0`](https://github.com/Robert-Velhorst/AAA-Software-Development-standards-dashboard/releases/tag/v0.1.0) on `main` commit `f25970aec9f4` (with attached `aaa-self-check.sarif` & `THIRD_PARTY_NOTICES.md`).
* **Container Registry:** `ghcr.io/robert-velhorst/aaa-software-development-standards-dashboard:0.1.0` (and `:latest`).
* **Branch Protection:** Active GitHub Repository Ruleset `29669827` enforcing pull requests, linear non-force history, deletion protection, and 7 required CI/Security/DAST/Container status checks.
* **Branch Hygiene:** Single long-lived branch (`main` only) with Dependabot configured cleanly for ADR-0001 Node 22 LTS pinning and grouped updates.

---

## Feature Coverage Summary (`dev/FEATURES.md`)

| Status | Count | Scope |
| --- | --- | --- |
| `✅ Werkt` | **47** | Full synthetic & unit/integration/E2E/CI/DAST verified implementation across all 7 domain areas |
| `🟡 Deels` | **3** | Core code & synthetic checks verified; external live infrastructure pending (`#9` Hetzner VPS proxy cutover, `#27` external SMTP relay, `#41` live off-box StorageBox backup) |
| `⬜ Nog te bouwen` | **0** | Zero unbuilt core scoreboard modules remain |
| `⛔ Bewust niet geautomatiseerd` | **9** | Explicitly excluded write/coding-agent/commercial scopes per `PROJECT_DIRECTION.md` |

---

## Remaining Open Issues (External / Live Infrastructure Scope)

In keeping with honest verification reporting, issues requiring external production/sandbox infrastructure credentials remain open until executed on live targets:

| Issue | Scope | Dependency |
| --- | --- | --- |
| `#68` `[EPIC-LIVE]` | Parent Epic for live staging & production drills (`#120`–`#123`) | External credentials / VPS |
| `#120` `[LIVE-01]` | Live read-only GitHub App/PAT `ETag`/`304` & scope-audit verification | Live GitHub sandbox org token |
| `#121` `[LIVE-02]` | Live `PortfolioSnapshotImportV1` + GraphQL `ProjectV2` roundtrip | Live GitHub ProjectV2 token |
| `#122` `[LIVE-03]` & `#9` | Live Hetzner EU VPS deployment, DNS/Caddy TLS HTTP/3 cutover & live Playwright smoke | Live Hetzner EU host & domain |
| `#123` `[LIVE-04]` & `#41` | Live `sqlite3 .backup` + `zstd` + `age`/StorageBox off-box encrypted restore drill | Live Hetzner EU host & off-box key |
| `#27` `[FEAT-OPS-01]` | Live external SMTP email digest delivery beyond tested webhook/SSRF/cooldown routing | Live SMTP relay credentials |
