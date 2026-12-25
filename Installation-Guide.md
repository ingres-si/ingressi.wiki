# Installation Guide

Install **Ingressi** (formerly Caddy Proxy Manager) with Docker Compose.

> **Canonical references:** [Configuration reference](https://github.com/ingres-si/ingressi/blob/develop/documentation/configuration.md) · [Security](https://github.com/ingres-si/ingressi/blob/develop/documentation/security.md) · [PostgreSQL](https://github.com/ingres-si/ingressi/blob/develop/documentation/postgresql.md) · [Upgrade notes](https://github.com/ingres-si/ingressi/blob/develop/documentation/upgrade-notes.md) · [Upgrading from Caddy Proxy Manager](https://github.com/ingres-si/ingressi/blob/develop/documentation/upgrading-to-ingressi.md)

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Quick Start (SQLite)](#quick-start-sqlite)
3. [Optional: PostgreSQL 19](#optional-postgresql-19)
4. [Optional: GeoIP Databases](#optional-geoip-databases)
5. [Verify Signed Images](#verify-signed-images)
6. [First Login](#first-login)
7. [Upgrading](#upgrading)
8. [Data Persistence and Backups](#data-persistence-and-backups)
9. [Troubleshooting](#troubleshooting)

---

## Prerequisites

- 64-bit Linux server (or macOS / Windows WSL2 for testing)
- Docker Engine and Docker Compose plugin v2 (`docker compose version`; v2.24+ for the bundled PostgreSQL override)
- Ports `80` and `443` reachable for ACME HTTP-01/TLS-ALPN-01 (or use [DNS-01](DNS-Provider-Configuration) for private/wildcard domains)
- Port `3000` for initial setup — bind it to `127.0.0.1:3000:3000` or firewall it once you access the dashboard through a proxy host
- Published multi-arch images: `linux/amd64` and `linux/arm64` on `ghcr.io/ingres-si/` (`ingressi-web`, `ingressi-caddy`, `ingressi-l4-port-manager`)

---

## Quick Start (SQLite)

### 1. Clone and create `.env`

```bash
git clone https://github.com/ingres-si/ingressi.git
cd ingressi
cp .env.example .env
chmod 600 .env
```

### 2. Set required secrets

`.env.example` leaves `SESSION_SECRET`, `ADMIN_PASSWORD`, and `CLICKHOUSE_PASSWORD` empty. The web container refuses to start with empty or example values and exits so Docker restarts it (`docker compose logs web` explains which value failed).

```bash
openssl rand -base64 32   # SESSION_SECRET
openssl rand -base64 32   # CLICKHOUSE_PASSWORD (if clickhouse profile is enabled)
```

Edit `.env`:

```env
SESSION_SECRET=<generated-32+-chars>
ADMIN_USERNAME=admin
ADMIN_PASSWORD=<12+-chars-with-upper-lower-digit-and-symbol>
COMPOSE_PROFILES=clickhouse
CLICKHOUSE_PASSWORD=<generated-32+-chars>

# Set to your public HTTPS dashboard URL (required for OAuth, 2FA/passkeys, forward auth)
BASE_URL=http://localhost:3000
```

- **Analytics:** ClickHouse is enabled by default via `COMPOSE_PROFILES=clickhouse`. Remove `clickhouse` from `COMPOSE_PROFILES` and leave `CLICKHOUSE_PASSWORD` empty to run without analytics.
- **Passwords with `#`:** Do not include `#` unquoted in `.env` values (Compose treats it as a comment).
- **Back up `SESSION_SECRET`** alongside your database — it encrypts DNS provider credentials, OAuth secrets, variables/secrets, certificate/CA private keys, and sync tokens.

### 3. Start the stack

```bash
docker compose up -d
docker compose ps
```

---

## Optional: PostgreSQL 19

SQLite (`ingressi.db`) is the default. To run on PostgreSQL 16+ instead (the bundled override runs **PostgreSQL 19**):

```bash
echo "POSTGRES_PASSWORD=$(openssl rand -hex 32)" >> .env
docker compose -f docker-compose.yml -f docker-compose.postgres.yml up -d
```

To omit the `-f` flags going forward, add `COMPOSE_FILE=docker-compose.yml:docker-compose.postgres.yml` to `.env`.

See [documentation/postgresql.md](https://github.com/ingres-si/ingressi/blob/develop/documentation/postgresql.md) for using your own PostgreSQL server, copying an existing SQLite install, upgrading PostgreSQL 17 → 19, and running multiple dashboard replicas.

---

## Optional: GeoIP Databases

For country, continent, and ASN analytics, access lists, and geo blocking, create a free MaxMind account and add the `geoipupdate` profile:

```env
COMPOSE_PROFILES=clickhouse,geoipupdate
GEOIPUPDATE_ACCOUNT_ID=<account-id>
GEOIPUPDATE_LICENSE_KEY=<license-key>
```

Apply with `docker compose up -d`. The `ingressi-geoipupdate` container refreshes `GeoLite2-Country.mmdb` and `GeoLite2-ASN.mmdb` every 72 hours.

---

## Verify Signed Images

Release images are signed with Sigstore cosign keyless signing (cosign 3 or later):

```bash
cosign verify ghcr.io/ingres-si/ingressi-web:latest \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity-regexp '^https://github\.com/ingres-si/ingressi/\.github/workflows/docker-build-trusted\.yml@refs/(heads|tags)/'
```

The same check works for `ingressi-caddy` and `ingressi-l4-port-manager`. Each GitHub release also attaches a CycloneDX source SBOM.

---

## First Login

1. Open `http://<your-server>:3000/login`.
2. Sign in with `ADMIN_USERNAME` and `ADMIN_PASSWORD`.
3. Follow the **Setup checklist** on the Overview page (domain, first proxy host, analytics, teammates, SSO).
4. Set `BASE_URL` to your HTTPS dashboard URL (e.g. `https://dash.example.com`) before enabling OAuth, MFA/passkeys, or forward auth, then apply with:
   ```bash
   docker compose up -d --force-recreate web
   ```
   (`docker compose restart` does **not** re-read `.env`.)

---

## Upgrading

Always read the [upgrade notes](https://github.com/ingres-si/ingressi/blob/develop/documentation/upgrade-notes.md) for every release since yours, then run:

```bash
docker compose pull && docker compose up -d
```

- **Upgrading from Caddy Proxy Manager (v1.x)?** Read [upgrading-to-ingressi.md](https://github.com/ingres-si/ingressi/blob/develop/documentation/upgrading-to-ingressi.md). Run the upgrade in the **same directory** (Docker Compose names volumes after the project directory; otherwise set `COMPOSE_PROJECT_NAME`).
- **PostgreSQL 17 → 19 (v2.13.0+):** Dump your database **before** updating `docker-compose.postgres.yml`, recreate `postgres` on a fresh volume, and restore the dump before starting `web`.
- **Multiple PostgreSQL replicas:** Stop every replica before starting a new release (do not let Watchtower roll them one at a time).

---

## Data Persistence and Backups

Docker volumes used by the default stack:
- `caddy-manager-data` — SQLite database (`ingressi.db`), node id, L4 port files
- `caddy-data` — ACME certificates and state
- `caddy-config` — Caddy runtime config
- `caddy-logs` — access logs, `waf-audit.log`, `tls-issuance.log`
- `geoip-data` — MaxMind `.mmdb` databases
- `clickhouse-data` — traffic analytics (when enabled)
- `acme-ca` — custom ACME CA root certificate

If you switch to bind mounts, see [[Rootless Docker Operation]] for required UID/GID ownership (especially `chgrp 10000 caddy-logs && chmod 2770 caddy-logs`).

For automated encrypted backups to S3-compatible storage, see [ee/docs/scheduled-backups.md](https://github.com/ingres-si/ingressi/blob/develop/ee/docs/scheduled-backups.md).

---

## Troubleshooting

See [[Troubleshooting]] for startup errors, TLS issuance failures, database migrations, `caddy-logs` permissions, WAF logs, and instance sync issues.
