# Feature Guide: Instance Sync

Push configuration from a master Caddy Proxy Manager instance to one or more slave instances.

## Table of Contents

1. [Overview](#overview)
2. [How It Works](#how-it-works)
3. [Setup](#setup)
4. [Environment Variable Configuration](#environment-variable-configuration)
5. [UI Configuration](#ui-configuration)
6. [Periodic Sync](#periodic-sync)
7. [Security Considerations](#security-considerations)
8. [Limitations](#limitations)
9. [Troubleshooting](#troubleshooting)

---

## Overview

Instance Sync lets you maintain multiple Caddy Proxy Manager nodes where one **master** pushes its configuration to one or more **slaves** automatically after every change.

Use cases:
- Geographic redundancy (run instances in different regions)
- Staging/production parity (keep a staging node in sync with production config)
- Read-only replica for inspecting config without risking production

---

## How It Works

1. Every time the master saves a configuration change (proxy host, certificate, access list, settings), it immediately pushes a full sync payload to each configured slave.
2. The slave receives the payload at `/api/instances/sync`, authenticates with a Bearer token, and applies the configuration.
3. Optionally, the master can also sync on a periodic interval as a fallback.

**What is synced:**
- Proxy hosts
- Imported certificates
- Access lists
- Settings (ACME email, Cloudflare, Authentik, etc.)

**What is NOT synced:**
- User accounts and passwords
- OAuth linked identities
- WAF events log
- Audit log

---

## Setup

### Step 1: Configure the slave

Set these environment variables on the slave instance:

```bash
INSTANCE_MODE=slave
INSTANCE_SYNC_TOKEN=<your-secret-token-32-chars-minimum>
```

Generate a token:
```bash
openssl rand -base64 32
```

### Step 2: Configure the master

Set these environment variables on the master instance:

```bash
INSTANCE_MODE=master
```

Then add slaves either via environment variable (see below) or via the UI (Settings → Instance Sync).

### Step 3: Verify

After the master saves any configuration change, check the slave to confirm the change propagated.

---

## Environment Variable Configuration

Configure the master entirely without touching the UI (useful for infrastructure-as-code).

### Single slave

```bash
INSTANCE_MODE=master
INSTANCE_SLAVES='[{"name":"replica","url":"https://replica.example.com","token":"your-32-char-token"}]'
```

### Multiple slaves

```bash
INSTANCE_SLAVES='[
  {"name":"eu-replica","url":"https://eu.example.com","token":"token-for-eu"},
  {"name":"us-replica","url":"https://us.example.com","token":"token-for-us"}
]'
```

### Docker Compose example

```yaml
services:
  web-master:
    image: ghcr.io/fuomag9/caddy-proxy-manager:latest
    environment:
      INSTANCE_MODE: master
      INSTANCE_SLAVES: '[{"name":"slave1","url":"http://web-slave:3000","token":"your-32-char-token"}]'
      INSTANCE_SYNC_ALLOW_HTTP: "true"   # required for HTTP URLs
      # ... other env vars

  web-slave:
    image: ghcr.io/fuomag9/caddy-proxy-manager:latest
    environment:
      INSTANCE_MODE: slave
      INSTANCE_SYNC_TOKEN: "your-32-char-token"
      # ... other env vars
```

### All instance sync variables

| Variable | Description | Default |
|----------|-------------|---------|
| `INSTANCE_MODE` | `standalone`, `master`, or `slave` | `standalone` |
| `INSTANCE_SYNC_TOKEN` | Bearer token for slave authentication | — |
| `INSTANCE_SLAVES` | JSON array of slave configs | — |
| `INSTANCE_SYNC_INTERVAL` | Periodic sync interval in seconds (`0` = off) | `0` |
| `INSTANCE_SYNC_ALLOW_HTTP` | Allow sync to HTTP slave URLs | `false` |
| `INSTANCE_SYNC_MAX_BYTES` | Max sync payload size in bytes | `10485760` (10 MB) |
| `INSTANCE_SYNC_RATE_MAX` | Max sync requests per window | `60` |
| `INSTANCE_SYNC_RATE_WINDOW_MS` | Rate limit window in milliseconds | `60000` |

See [[Environment Variables Reference]] for full details.

---

## UI Configuration

On the master, open **Settings → Instance Sync** to add and manage slaves from the web interface.

For each slave you can:
- Set a name and URL
- Set a sync token
- Trigger an immediate manual sync
- View last sync status

Environment-variable-configured slaves appear in the UI as read-only.

---

## Periodic Sync

By default, sync is push-only (triggered by every config change). Enable periodic sync as a safety net for missed updates:

```bash
# Sync every 60 seconds
INSTANCE_SYNC_INTERVAL=60
```

Minimum interval: 30 seconds. Values below 30 are ignored.

Periodic sync is a supplement to push sync, not a replacement.

---

## Security Considerations

- **Use HTTPS slave URLs in production.** HTTP transmits the sync token in plaintext.
- Set `INSTANCE_SYNC_ALLOW_HTTP=true` only for trusted internal networks (e.g., Docker bridge networks, private VPCs).
- Tokens are stored encrypted in the master's database (AES-256-GCM, keyed from `SESSION_SECRET`).
- When set via environment variable, the token cannot be changed from the UI (env var takes precedence).

---

## Limitations

- **User accounts** are not synced. Each instance has its own users.
- **Session state** is not shared. A session on the master is not valid on a slave.
- **Active-active** deployments are not supported. Only the master should write configuration.
- **Rate limiting** is per-instance and in-memory.

---

## Troubleshooting

### Slave not receiving updates

Checks:
1. Confirm `INSTANCE_MODE=slave` and `INSTANCE_SYNC_TOKEN` are set on the slave.
2. Confirm the slave URL is reachable from the master (`curl <slave-url>/api/instances/sync`).
3. If using HTTP, confirm `INSTANCE_SYNC_ALLOW_HTTP=true` is set on the master.
4. Check the master container logs for sync errors:
   ```bash
   docker compose logs web | grep -i sync
   ```

### Sync token mismatch

The token in `INSTANCE_SLAVES` (or configured via UI on the master) must exactly match `INSTANCE_SYNC_TOKEN` on the slave.

### Slave keeps reverting to old config

The slave applies whatever the master sends. If the master's config looks wrong, check the master's database — the slave mirrors it exactly.

---

## Related Documentation

- [[Environment Variables Reference]]
- [[Security Configuration]]
- [[Installation Guide]]
- [[Troubleshooting]]

---

**Need help?** [Open an issue](https://github.com/fuomag9/caddy-proxy-manager/issues) with instance mode, connection details (no tokens), and relevant logs.
