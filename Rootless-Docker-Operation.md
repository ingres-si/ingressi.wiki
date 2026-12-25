# Rootless Docker Operation

Run **Ingressi** containers as non-root users (`PUID` / `PGID`), configure bind-mount permissions safely, and avoid `caddy-logs` disk-fill pitfalls.

> **Canonical references:** [Security](https://github.com/ingres-si/ingressi/blob/develop/documentation/security.md) · [Configuration](https://github.com/ingres-si/ingressi/blob/develop/documentation/configuration.md)

## Default UID / GID

Ingressi separates the web dashboard and Caddy into distinct non-root users:

| Service | Container | Default `PUID` | Default `PGID` |
| --- | --- | --- | --- |
| `web` | `ingressi-web` | `10001` | `10001` |
| `caddy` | `ingressi-caddy` | `10000` | `10000` |

These are **build-time arguments** (`build.args.PUID` and `build.args.PGID` in `docker-compose.yml`), not runtime environment variables.

```yaml
services:
  web:
    build:
      args:
        PUID: ${PUID:-10001}
        PGID: ${PGID:-10001}

  caddy:
    build:
      args:
        PUID: ${PUID:-10000}
        PGID: ${PGID:-10000}
```

## Named Volumes vs Bind Mounts

- **Named volumes (recommended default):** Docker initializes volume ownership from the image automatically.
- **Bind mounts:** You must create host directories and match ownership/group permissions before starting the stack, or containers fail with `permission denied` or disable log cleanup silently.

## Critical: `caddy-logs` Permissions

When using a bind mount for `caddy-logs`:

```bash
chgrp 10000 caddy-logs
chmod 2770 caddy-logs
```

**Why this matters:**
- Caddy ≥ 2.11 uses timberjack log rotation, which **lists** the directory to gzip and prune rolled access logs.
- If `caddy-logs/` is write-only for GID `10000`, cleanup is silently disabled and rolled logs can fill the disk.
- Setgid (`2770`) ensures new files (`access.log`, `waf-audit.log`, `waf-rules.log`, `tls-issuance.log`) inherit group `10000` and stay group-writable so `ingressi-web` can truncate `waf-audit.log` in place after ingestion.

## Other Bind-Mount Directories

When bind-mounting the other directories with default UIDs/GIDs:

```bash
mkdir -p data caddy-data caddy-config caddy-logs geoip-data acme-ca
chown -R 10001:10001 data
chown -R 10000:10000 caddy-data caddy-config
chgrp 10000 caddy-logs && chmod 2770 caddy-logs
chmod 0777 acme-ca   # shared custom ACME CA root written by web, read by caddy
```

## Caddy XDG Directories

Inside `ingressi-caddy`, Caddy sets:
- `XDG_CONFIG_HOME=/config`
- `XDG_DATA_HOME=/data`

Both directories are owned by `caddy:caddy` (`10000:10000`). Always mount Caddy's persistent volumes to `/data` and `/config` (never `/root/.local/share/caddy`).

## Custom `PUID` / `PGID`

If you build locally to match a host user:

```bash
PUID=$(id -u) PGID=$(id -g) docker compose build
docker compose up -d
```

Note that setting `PUID`/`PGID` in `.env` has no effect on prebuilt images pulled from `ghcr.io/ingres-si/ingressi-*`.

## Caddy Admin Socket

By default, `ingressi-caddy` exposes its admin API over a Unix socket inside the shared `/run/caddy-admin` volume (`CADDY_ADMIN_SOCKET=/run/caddy-admin/admin.sock`, mode `0755`). When running dashboard replicas across separate hosts, leave `CADDY_ADMIN_SOCKET` empty and set `CADDY_ADMIN_LISTEN=0.0.0.0:2019` on a private network only (never expose port `2019` publicly).

## Troubleshooting

- **`permission denied` writing `/app/data/ingressi.db`:** Ensure `data/` is owned by `10001:10001`.
- **Disk filling with old access logs:** Verify `caddy-logs/` is `2770` and group-owned by `10000` (`ls -ld caddy-logs`).
- **Missing WAF events or growing `waf-audit.log`:** Ensure `waf-audit.log` is group-writable so `web` can truncate it after ingestion.
- **No TLS error details on Certificates page:** Ensure `tls-issuance.log` can be created and read inside `caddy-logs/`.

## Related Documentation

- [[Installation Guide]] · [[Troubleshooting]]
- [Security (canonical docs)](https://github.com/ingres-si/ingressi/blob/develop/documentation/security.md)
