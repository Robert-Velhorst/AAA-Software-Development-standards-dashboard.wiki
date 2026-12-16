# Deployment and Operations (Hetzner EU)

Per `DEPLOYMENT_TARGET.md`, hosted deployments run exclusively on **self-hosted Hetzner EU infrastructure** inside hardened, unprivileged Linux containers fronted by **Caddy 2**. Third-party serverless PaaS providers (such as Vercel) and unencrypted live `.sqlite` file copies (`cp`) are explicitly forbidden and guarded by CI (`check-sanitization` & `check-invariants`).

---

## 1. Container Image & Security Profile

The multi-stage build in [`ops/hetzner/Dockerfile`](https://github.com/Robert-Velhorst/AAA-Software-Development-standards-dashboard/blob/main/ops/hetzner/Dockerfile) is published automatically to GitHub Container Registry on `main` pushes and `v*` SemVer tags:

```text
ghcr.io/robert-velhorst/aaa-software-development-standards-dashboard:latest
```

* **Runtime Base:** `node:22.24.0-bookworm-slim` (~`90.6 MB` verified OCI image size; budget `< 600 MB`)
* **Least Privilege:** Non-root `USER 10001:10001`, `read_only: true` root filesystem (in `compose.hetzner.yml`), `cap_drop: [ALL]`, `no-new-privileges: true`, `/tmp` tmpfs (`noexec,nosuid,size=64m`)
* **Memory Budget:** Bounded V8 heap / `<= 256 MB` runtime smoke verification in CI (`42.18 MiB` observed idle/synthetic baseline)

---

## 2. Production Docker Compose & Caddy 2 Reverse Proxy

Files: [`ops/hetzner/compose.hetzner.yml`](https://github.com/Robert-Velhorst/AAA-Software-Development-standards-dashboard/blob/main/ops/hetzner/compose.hetzner.yml), [`ops/hetzner/Caddyfile`](https://github.com/Robert-Velhorst/AAA-Software-Development-standards-dashboard/blob/main/ops/hetzner/Caddyfile), [`docs/HETZNER_DEPLOY.md`](https://github.com/Robert-Velhorst/AAA-Software-Development-standards-dashboard/blob/main/docs/HETZNER_DEPLOY.md).

### Edge Proxy Highlights (`Caddyfile`)

* Terminates automatic TLS 1.3 + HTTP/3 (`443/tcp` & `443/udp`) with `encode zstd gzip`
* Injects `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, and `X-Robots-Tag: noindex, nofollow`
* Restricts `/metrics` to `remote_ip private_ranges 127.0.0.1 ::1` (`403` externally, plus `AAA_METRICS_TOKEN` Bearer gate inside Fastify)
* Configures `flush_interval -1` on reverse proxy so Server-Sent Events (`/api/v1/events/stream`) stream without buffering delays

### Initial Host Setup

```bash
sudo install -d -m 0700 -o 10001 -g 10001 /opt/aaa/data
sudo install -d -m 0700 -o root -g root /opt/aaa/config /opt/aaa/secrets
# Configure /opt/aaa/.env.prod (chmod 0600) and /opt/aaa/config/targets.yaml

docker compose -f ops/hetzner/compose.hetzner.yml config
docker compose -f ops/hetzner/compose.hetzner.yml pull
docker compose -f ops/hetzner/compose.hetzner.yml up -d
curl -fsS http://127.0.0.1:8080/api/readyz
```

---

## 3. SQLite WAL Online Backup & Encrypted Restore Drill

Live SQLite WAL files must **never** be copied using standard file `cp`. Instead:

* [`ops/hetzner/backup.sh`](https://github.com/Robert-Velhorst/AAA-Software-Development-standards-dashboard/blob/main/ops/hetzner/backup.sh) executes `sqlite3 .backup` -> `PRAGMA integrity_check` -> `zstd` compression -> `age` encryption (keys kept outside repo & database) -> `14d` local / `30d` remote pruning and writes backup heartbeat status.
* [`ops/hetzner/systemd/aaa-backup.service`](https://github.com/Robert-Velhorst/AAA-Software-Development-standards-dashboard/blob/main/ops/hetzner/systemd/aaa-backup.service) & [`aaa-backup.timer`](https://github.com/Robert-Velhorst/AAA-Software-Development-standards-dashboard/blob/main/ops/hetzner/systemd/aaa-backup.timer) automate nightly execution.
* [`scripts/verify-sqlite-restore.sh`](https://github.com/Robert-Velhorst/AAA-Software-Development-standards-dashboard/blob/main/scripts/verify-sqlite-restore.sh) verifies clean-room SQLite `.backup` restoration in CI (`PRAGMA integrity_check` & exact table parity).

---

## 4. Monitoring & Rollback

* **Grafana & Prometheus:** Dashboards and alert definitions live in [`ops/hetzner/monitoring/grafana-dashboard.json`](https://github.com/Robert-Velhorst/AAA-Software-Development-standards-dashboard/blob/main/ops/hetzner/monitoring/grafana-dashboard.json) and [`ops/hetzner/monitoring/prometheus-alerts.yml`](https://github.com/Robert-Velhorst/AAA-Software-Development-standards-dashboard/blob/main/ops/hetzner/monitoring/prometheus-alerts.yml).
* **Host Sizing Script:** [`ops/hetzner/scripts/host-profile.sh`](https://github.com/Robert-Velhorst/AAA-Software-Development-standards-dashboard/blob/main/ops/hetzner/scripts/host-profile.sh) captures Linux host telemetry and cgroup/process footprint baselines.
* **Rollback:** Pin the previous immutable `sha-...` or `v*.*.*` GHCR digest in `ops/hetzner/compose.hetzner.yml`, restore the matching pre-upgrade `.backup` archive if migrations advanced, and re-verify `/api/healthz` and `/api/readyz`.
