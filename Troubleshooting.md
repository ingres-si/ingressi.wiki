# Troubleshooting

Diagnose and fix common issues in **Ingressi** (formerly Caddy Proxy Manager).

## Quick Diagnostics

```bash
docker compose ps
docker compose logs --tail=100 web
docker compose logs --tail=100 caddy
docker compose config --quiet
```

Remember: `docker compose restart` does **not** re-read `.env`. Always run `docker compose up -d --force-recreate web` after changing environment variables.

---

## Startup & Environment Issues

### Container exits immediately after start
Since v2.4.0, the web container exits cleanly on startup failure (instead of returning HTTP 500 for every request) so Docker restarts it. Check:
```bash
docker compose logs web
```
Common causes:
- **`SESSION_SECRET` shorter than 32 characters or is a shipped placeholder** — generate one with `openssl rand -base64 32`.
- **`ADMIN_PASSWORD` does not meet policy or is a documented example** — use 12+ characters with uppercase, lowercase, a digit, and a symbol.
- **`CLICKHOUSE_PASSWORD` empty while `clickhouse` profile is enabled** — generate a password or remove `clickhouse` from `COMPOSE_PROFILES`.
- **`#` in `.env` password** — Docker Compose treats unquoted `#` as a comment.

### Settings in `.env` seem ignored
Check that the variable is passed through to the `web` service in `docker-compose.yml`, and recreate the container with `docker compose up -d --force-recreate web`.

---

## Database & PostgreSQL Issues

### PostgreSQL container exits after upgrading to v2.13.0+
The bundled `docker-compose.postgres.yml` moved from **PostgreSQL 17** to **PostgreSQL 19**. A PostgreSQL 17 volume cannot start under PostgreSQL 19.
- Your data is untouched.
- Revert temporarily to PostgreSQL 17, take a `pg_dump`, recreate the `postgres` volume for PostgreSQL 19, and restore the dump **before** starting `web`.
- See [documentation/postgresql.md](https://github.com/ingres-si/ingressi/blob/develop/documentation/postgresql.md#upgrades).

### SQLite database reset / permissions
The SQLite file is `/app/data/ingressi.db` (older v1 installs may still use `caddy-proxy-manager.db`).
- On startup, Ingressi strips world permission bits from the SQLite file and its `-wal`/`-shm`/`-journal` files.
- For bind mounts, ensure `data/` is owned by `10001:10001`.

### Running multiple PostgreSQL replicas
- Stop **every** replica before upgrading to a new release; never let Watchtower replace them one at a time.
- Every replica needs its own `/app/data` volume (for its unique `node-id`), while sharing `caddy-logs` and `acme-ca`.

---

## Certificate & TLS Issuance Issues

### Why a certificate is not issued
Since v2.7.0, Ingressi writes Caddy's certificate logger errors to `tls-issuance.log` in the `caddy-logs` volume and displays the sanitized last error on:
- the **Certificates** page,
- the proxy host's **Overview** tab, and
- **Needs attention**.

A host without a certificate 15 minutes after saving is flagged as **No certificate issued**.

### DNS-01 challenge failures
- **Hetzner:** Tokens from the legacy `dns.hetzner.com` console no longer work — create a **Hetzner Cloud API** token in `console.hetzner.com`.
- **DigitalOcean:** Current builds expect `auth_token` (saved legacy `api_token` entries are converted automatically).
- **Slow propagation (e.g. netcup, ClouDNS):** Increase **Propagation Delay** / **Propagation Timeout** under **Certificates → Certificate settings → DNS-01 providers**.
- **Verify DNS:** `dig _acme-challenge.example.com TXT`
- See [[DNS Provider Configuration]].

### Certificate key type compatibility
As of v2.13.0, Caddy requests **ECDSA P-384** keys by default (Chrome stops trusting P-256 CA keys in March 2027). If a legacy client or custom ACME directory requires RSA, switch **Key type** to **RSA 4096** under **Certificates → Certificate settings → Certificate authority**.

---

## Caddy Apply & Rollback Issues

### Saved change says it is not live
Since v2.11.0, if Caddy rejects a configuration change (invalid certificate, uncompilable WAF rule, port already in use), Ingressi **rolls back** the change instead of leaving a broken config blocking future applies. The error message names where Caddy rejected it.

### L4 ports disappear after recreating Caddy
Since v2.13.0, the `ingressi-l4-port-manager` sidecar checks whether Caddy's container still publishes the L4 ports and reapplies them automatically. Verify the sidecar is running (`docker compose ps`) and has access to `caddy-manager-data`.

---

## `caddy-logs` Permissions & Disk Usage

### Disk fills with un-pruned access logs
Caddy's log roller (timberjack) must be able to **list** `caddy-logs/`. On bind mounts:
```bash
chgrp 10000 caddy-logs
chmod 2770 caddy-logs
```

### `waf-audit.log` keeps growing
`ingressi-web` truncates `waf-audit.log` in place after ingesting events. Make sure `caddy-logs/` is `2770` and group-owned by `10000` so files stay group-writable.

---

## Authentication, OAuth, MFA & Forward Auth

### 2FA/passkeys, OAuth, or forward auth fail or redirect to `localhost:3000`
Set `BASE_URL` to your exact public HTTPS dashboard URL (e.g. `https://dash.example.com`) and run `docker compose up -d --force-recreate web`.

### Forward auth on a non-standard port (e.g. `:8443`)
Set `FORWARD_AUTH_ALLOWED_PORTS=8443` in `.env` and recreate `web`.

### Upstreams receive deprecated header names
Forward auth now sends `X-Ingressi-User`, `X-Ingressi-Email`, `X-Ingressi-Groups`, and `X-Ingressi-User-Id` (the session cookie is `_ingressi_fa`). Deprecated `X-CPM-*` headers and `_cpm_fa` still work during migration.

### WebSockets behind sign-in or WAF
- WebSockets on sign-in protected hosts were fixed in v2.8.1.
- As of v2.13.0, the WAF **inspects WebSocket upgrade requests** like any other request. The old **WebSockets** toggle was removed because Caddy always proxies WebSockets.

### Portal login rate limits behind a reverse proxy/CDN
Configure `TRUSTED_CLIENT_IP_HEADER` only when every path to Ingressi overwrites that header; otherwise leave it unset and configure **Host defaults → Trusted proxies** (and **PROXY protocol from** for TCP load balancers).

---

## WAF Issues

### Empty `[hostname ""]` in `waf-rules.log`
Coraza populates `[hostname ""]` from a server field the Caddy connector does not provide. For Fail2Ban or SIEM ingestion, read **`waf-audit.log`** (JSON lines containing the `Host` header, URI, client IP, and matched rule IDs).

### Custom WAF directives silently skipped
Ingressi drops unsafe or unparseable SecLang directives (file-read operators outside `@owasp_crs/*.data`, `setenv`, `ctl:ruleEngine`, duplicate rule IDs, multi-line `\` continuations) and logs `[waf] <source>: N custom directive line(s) are not sent to Caddy`. Check the **WAF settings** page for dropped lines.

### Binary APIs (protobuf, gRPC, octet-stream) trigger many false positives
Non-form/multipart/JSON/XML bodies are inspected as a single raw value (no longer form-parsed). Exclude CRS rule `920420` for paths that accept those content types.

---

## Secret Decryption Issues

If logs report HKDF/AES-GCM decryption failures after changing `SESSION_SECRET`:
- Add the previous value(s) to `SESSION_SECRET_PREVIOUS` (comma-separated) and recreate `web` so stored secrets re-encrypt automatically on startup.
- Remove `SESSION_SECRET_PREVIOUS` once startup logs confirm re-encryption succeeded (and any instance sync replicas have synced once).
- If the old `SESSION_SECRET` is lost, affected DNS provider credentials, OAuth secrets, variables/secrets, and CA keys must be re-entered.

---

## Instance Sync Issues

- **Master cannot fetch slave sync key (`404`/`405`):** Ensure reverse proxies in front of replicas forward both `GET` and `POST` on `/api/instances/sync` (with `Authorization` and query string) and do **not** cache `GET` (`Cache-Control: no-store`).
- **Key changed error:** If the slave rotated `SESSION_SECRET`, set `SESSION_SECRET_PREVIOUS` on the slave and retry so it sends a rotation proof. Otherwise verify the key ID on the slave's **Instance sync** page before re-pinning.
- See [documentation/instance-sync.md](https://github.com/ingres-si/ingressi/blob/develop/documentation/instance-sync.md).

---

## Related Documentation

- [[Installation Guide]] · [[Rootless Docker Operation]] · [[DNS Provider Configuration]] · [[OAuth Authentication Setup]]
- [Upgrade notes](https://github.com/ingres-si/ingressi/blob/develop/documentation/upgrade-notes.md)
- [GitHub Issues](https://github.com/ingres-si/ingressi/issues) · [GitHub Discussions](https://github.com/ingres-si/ingressi/discussions)
