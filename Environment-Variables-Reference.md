# Environment Variables Reference

Configuration variables for Caddy Proxy Manager, including the ones you actually need to set and the ones that just work out of the box.

## Table of Contents

1. [Required Security Variables](#required-security-variables)
2. [Application Configuration](#application-configuration)
3. [OAuth2/OIDC Authentication](#oauth2oidc-authentication)
4. [Rate Limiting](#rate-limiting)
5. [Instance Sync](#instance-sync)
6. [ClickHouse Analytics](#clickhouse-analytics)
7. [Rootless Docker Operation](#rootless-docker-operation)
8. [Internal/Build Variables](#internalbuild-variables)
9. [Database-Persisted Settings](#database-persisted-settings)
10. [Environment Variable Checklist](#environment-variable-checklist)
11. [Troubleshooting](#troubleshooting)

---

## Required Security Variables

The app won't start in production without these three variables set correctly.

### SESSION_SECRET

Encryption key for session cookies and JWT tokens. **Required in production, minimum 32 characters.**

In production, the app checks that this is at least 32 characters and not a placeholder like "change-me-in-production". Each deployment needs its own unique secret.

Generate one:
```bash
openssl rand -base64 32
```

Example:
```bash
SESSION_SECRET="your-session-secret-32-chars-min"
```

**Important:** Changing this logs out all users immediately. Never commit it to version control.

**Warning:** Values stored in the database (DNS provider tokens, OAuth client secrets, instance API tokens, the instance sync master token, certificate private keys) are encrypted with a key derived from this secret. **Changing `SESSION_SECRET` makes those stored values undecryptable** — you will need to re-enter them. See [[Troubleshooting#secret-decryption-issues]].

Development mode uses a default value (which is obviously insecure).

---

### LEGACY_KEY_CUTOFF_DATE

**Description:** Controls how long secrets encrypted with the legacy key derivation (plain SHA-256 of `SESSION_SECRET`, used before HKDF was introduced) can still be decrypted.

- Default: `2026-06-01T00:00:00Z`
- Accepts an ISO 8601 date, or `never` to disable the cutoff entirely (temporary measure only)

After the cutoff, decryption falls back to the HKDF-derived key only; legacy-format secrets throw a "legacy key grace period has expired" error until they are re-entered and re-encrypted with the current key.

> **Note:** This only affects secrets whose stored format is outdated. If `SESSION_SECRET` itself changed, both the current and legacy keys fail — re-enter the affected tokens instead. See [[Troubleshooting#secret-decryption-issues]].

**Source:** `src/lib/secret.ts`

---

### ADMIN_USERNAME

Username for administrator login. **Required.**

Can be anything you want. The default is "admin" which works fine (only in development mode does it allow the insecure "admin" default).

Example:
```bash
ADMIN_USERNAME="admin"
```

Currently single-user only. RBAC is on the roadmap.

---

### ADMIN_PASSWORD

Password for administrator login. **Required, 12+ characters in production.**

Production enforces:
- At least 12 characters
- Uppercase (A-Z), lowercase (a-z), numbers (0-9), and special characters (!@#$%^&*)
- Can't be the default "admin"

Example:
```bash
ADMIN_PASSWORD="your-strong-password"
```

The app checks this at startup and refuses to start if it doesn't meet requirements. The password is hashed with bcrypt before storing in the database.

You can change it later from the profile page.

---

## Application Configuration

### BASE_URL

**Description:** Public-facing base URL of the application for external access.

| Property | Value |
|----------|-------|
| **Type** | String (URL) |
| **Required** | No |
| **Default** | `http://localhost:3000` |
| **Environment** | All |

**Usage:**
- OAuth redirect URIs
- Email links (future feature)
- CORS configuration
- NextAuth URL configuration

**Example:**
```bash
BASE_URL="https://proxy.example.com"
BASE_URL="http://192.168.1.100:3000"
```

**Validation:** None

**Related Variables:**
- `OAUTH_AUTHORIZATION_URL` - OAuth redirects use this base
- Used by Better Auth as the canonical base URL for callbacks

**Notes:**
- Include protocol (http:// or https://)
- No trailing slash
- Must match external access URL for OAuth to work correctly
- Used for generating absolute URLs in the application

**Source:** `src/lib/config.ts:154`, `docker-compose.yml:30`, `docker-compose.yml:37`

---

### CADDY_API_URL

**Description:** Caddy Admin API endpoint for configuration management.

| Property | Value |
|----------|-------|
| **Type** | String (URL) |
| **Required** | No |
| **Default** | Production: `http://caddy:2019`<br/>Development: `http://localhost:2019` |
| **Environment** | All |

**Usage:**
- Caddy configuration updates
- Certificate management
- Health checks
- Proxy host management

**Example:**
```bash
# Docker Compose (default - uses service name)
CADDY_API_URL="http://caddy:2019"

# Custom Caddy instance
CADDY_API_URL="http://192.168.1.50:2019"

# Different port
CADDY_API_URL="http://caddy:3000"
```

**Validation:** None

**Related Variables:** None

**Notes:**
- Port 2019 is Caddy's admin API (not public HTTP)
- Should NOT be exposed to public internet
- Must be accessible from web container
- Used for JSON API calls to configure Caddy
- Health check: `GET /config/`

**Source:** `src/lib/config.ts:8`, `src/lib/config.ts:153`, `docker-compose.yml:27`

---

### DATABASE_URL

**Description:** SQLite database connection string.

| Property | Value |
|----------|-------|
| **Type** | String (file:// URL) |
| **Required** | No |
| **Default** | `file:/app/data/caddy-proxy-manager.db` |
| **Environment** | All |

**Usage:**
- Drizzle ORM connection
- Database initialization
- Migrations

**Example:**
```bash
DATABASE_URL="file:/app/data/caddy-proxy-manager.db"
DATABASE_URL="file:/custom/path/database.db"
DATABASE_URL="file:./data/caddy-proxy-manager.db"  # Relative path
```

**Validation:** None

**Related Variables:** DATABASE_PATH

**Notes:**
- Only SQLite supported currently
- File path must be writable
- Docker volume recommended for persistence
- Format: `file:` prefix followed by path
- Can use relative or absolute paths

**Source:** `src/lib/db.ts`, `docker-compose.yml:34`, `drizzle.config.ts`

---

### DATABASE_PATH

**Description:** File system path to SQLite database (alternative to DATABASE_URL).

| Property | Value |
|----------|-------|
| **Type** | String (file path) |
| **Required** | No |
| **Default** | `/app/data/caddy-proxy-manager.db` (Docker) |
| **Environment** | All |

**Usage:**
- Fallback if DATABASE_URL not set
- Direct file path specification
- Database file location

**Example:**
```bash
DATABASE_PATH="/app/data/caddy-proxy-manager.db"
DATABASE_PATH="/custom/data/db.sqlite"
```

**Validation:** None

**Related Variables:** DATABASE_URL (takes precedence if both set)

**Notes:**
- DATABASE_URL takes precedence if both are set
- Must be absolute path in Docker containers
- Directory must exist and be writable
- Used in entrypoint scripts and DB initialization

**Source:** `docker-compose.yml:33`, `docker/web/entrypoint.sh`

---

### CERTS_DIRECTORY

**Description:** Directory for storing custom certificate files.

| Property | Value |
|----------|-------|
| **Type** | String (directory path) |
| **Required** | No |
| **Default** | `./data/certs` (relative to working directory) |
| **Environment** | All |

**Usage:**
- Custom certificate imports
- Certificate file storage
- Private key storage

**Example:**
```bash
CERTS_DIRECTORY="/app/data/certs"
CERTS_DIRECTORY="/custom/cert/path"
```

**Validation:** None

**Related Variables:** None

**Notes:**
- Directory must be writable
- Private keys stored unencrypted (security consideration)
- Separate from Caddy's automatic ACME certificates
- Permissions set to 0o700 (owner read/write/execute only)
- Created automatically if doesn't exist

**Source:** `src/lib/caddy.ts`

---

## OAuth2/OIDC Authentication

OAuth2/OIDC enables single sign-on with identity providers like Authentik, Keycloak, Auth0, etc.

### OAUTH_ENABLED

**Description:** Enable OAuth2/OIDC authentication.

| Property | Value |
|----------|-------|
| **Type** | Boolean |
| **Required** | No |
| **Default** | `false` |
| **Environment** | All |

**Example:**
```bash
OAUTH_ENABLED=true
OAUTH_ENABLED=false
```

**Validation:** Must be "true" or "false" (case-sensitive)

**Related Variables:** All OAUTH_* variables

**Notes:**
- OAuth login appears alongside credentials when enabled
- Requires all OAuth credentials to be configured
- Does not disable password authentication
- Setting to "true" requires OAUTH_CLIENT_ID, OAUTH_CLIENT_SECRET, and OAUTH_ISSUER

**Source:** `src/lib/config.ts:162`, `docker-compose.yml:46`

---

### OAUTH_PROVIDER_NAME

**Description:** Display name for OAuth provider on login page.

| Property | Value |
|----------|-------|
| **Type** | String |
| **Required** | No |
| **Default** | `OAuth2` |
| **Environment** | All |

**Example:**
```bash
OAUTH_PROVIDER_NAME="Authentik"
OAUTH_PROVIDER_NAME="Keycloak"
OAUTH_PROVIDER_NAME="Company SSO"
```

**Validation:** None

**Related Variables:** OAUTH_ENABLED

**Notes:**
- Cosmetic only, shown on login button ("Sign in with {name}")
- Use recognizable name for your users
- Doesn't affect OAuth functionality

**Source:** `src/lib/config.ts:163`, `docker-compose.yml:47`

---

### OAUTH_CLIENT_ID

**Description:** OAuth2 client ID from your identity provider.

| Property | Value |
|----------|-------|
| **Type** | String |
| **Required** | If OAUTH_ENABLED=true |
| **Default** | None |
| **Environment** | All |

**Example:**
```bash
OAUTH_CLIENT_ID="caddy-proxy-manager"
OAUTH_CLIENT_ID="1234567890abcdef"
```

**Validation:** Required if OAuth enabled

**Related Variables:** OAUTH_CLIENT_SECRET, OAUTH_ENABLED

**Notes:**
- Obtain from OAuth provider configuration
- Not sensitive (can be public in some OAuth flows)
- Used in authorization requests

**Source:** `src/lib/config.ts:164`, `docker-compose.yml:48`

---

### OAUTH_CLIENT_SECRET

**Description:** OAuth2 client secret from your identity provider.

| Property | Value |
|----------|-------|
| **Type** | String (secret) |
| **Required** | If OAUTH_ENABLED=true |
| **Default** | None |
| **Environment** | All |

**Example:**
```bash
OAUTH_CLIENT_SECRET="your-client-secret"
```

**Validation:** Required if OAuth enabled

**Related Variables:** OAUTH_CLIENT_ID, OAUTH_ENABLED

**Notes:**
- **SENSITIVE** - keep secure, never commit to version control
- Obtain from OAuth provider
- Used in token exchange

**Source:** `src/lib/config.ts:165`, `docker-compose.yml:49`

---

### OAUTH_ISSUER

**Description:** OIDC issuer URL for provider discovery.

| Property | Value |
|----------|-------|
| **Type** | String (URL) |
| **Required** | If OAUTH_ENABLED=true |
| **Default** | None |
| **Environment** | All |

**Usage:**
- OIDC discovery (auto-detects endpoints via `/.well-known/openid-configuration`)
- Token validation
- Provider verification

**Example:**
```bash
# Authentik
OAUTH_ISSUER="https://auth.example.com/application/o/caddy-proxy/"

# Keycloak
OAUTH_ISSUER="https://keycloak.example.com/realms/myrealm"

# Auth0
OAUTH_ISSUER="https://yourtenant.auth0.com/"
```

**Validation:** Required if OAuth enabled

**Related Variables:**
- OAUTH_AUTHORIZATION_URL (auto-discovered from issuer)
- OAUTH_TOKEN_URL (auto-discovered from issuer)
- OAUTH_USERINFO_URL (auto-discovered from issuer)

**Notes:**
- Must support OIDC discovery endpoint
- Include trailing slash if required by provider
- Auto-discovery preferred over manual URL configuration
- Discovery URL: `{OAUTH_ISSUER}/.well-known/openid-configuration`

**Source:** `src/lib/config.ts:166`, `docker-compose.yml:50`

---

### OAUTH_AUTHORIZATION_URL

**Description:** Manual override for OAuth authorization endpoint.

| Property | Value |
|----------|-------|
| **Type** | String (URL) |
| **Required** | No (auto-discovered from issuer) |
| **Default** | None (auto-discovered) |
| **Environment** | All |

**Usage:**
- Override auto-discovery
- Non-OIDC OAuth providers

**Example:**
```bash
OAUTH_AUTHORIZATION_URL="https://auth.example.com/oauth/authorize"
```

**Validation:** None

**Related Variables:** OAUTH_ISSUER

**Notes:**
- Only needed if OIDC discovery fails
- Prefer using OAUTH_ISSUER for auto-discovery
- Rarely needed with modern OIDC providers

**Source:** `src/lib/config.ts:167`, `docker-compose.yml:51`

---

### OAUTH_TOKEN_URL

**Description:** Manual override for OAuth token endpoint.

| Property | Value |
|----------|-------|
| **Type** | String (URL) |
| **Required** | No (auto-discovered from issuer) |
| **Default** | None (auto-discovered) |
| **Environment** | All |

**Usage:**
- Override auto-discovery
- Non-OIDC OAuth providers

**Example:**
```bash
OAUTH_TOKEN_URL="https://auth.example.com/oauth/token"
```

**Validation:** None

**Related Variables:** OAUTH_ISSUER

**Notes:**
- Only needed if OIDC discovery fails
- Prefer using OAUTH_ISSUER for auto-discovery

**Source:** `src/lib/config.ts:168`, `docker-compose.yml:52`

---

### OAUTH_USERINFO_URL

**Description:** Manual override for OAuth userinfo endpoint.

| Property | Value |
|----------|-------|
| **Type** | String (URL) |
| **Required** | No (auto-discovered from issuer) |
| **Default** | None (auto-discovered) |
| **Environment** | All |

**Usage:**
- Override auto-discovery
- Fetch user profile information

**Example:**
```bash
OAUTH_USERINFO_URL="https://auth.example.com/oauth/userinfo"
```

**Validation:** None

**Related Variables:** OAUTH_ISSUER

**Notes:**
- Only needed if OIDC discovery fails
- Prefer using OAUTH_ISSUER for auto-discovery

**Source:** `src/lib/config.ts:169`, `docker-compose.yml:53`

---

### OAUTH_ALLOW_AUTO_LINKING

**Description:** Automatically link OAuth accounts to existing users without passwords.

| Property | Value |
|----------|-------|
| **Type** | Boolean |
| **Required** | No |
| **Default** | `false` |
| **Environment** | All |

**Usage:**
- Automatic account linking
- User convenience

**Example:**
```bash
OAUTH_ALLOW_AUTO_LINKING=true
OAUTH_ALLOW_AUTO_LINKING=false
```

**Validation:** Must be "true" or "false"

**Related Variables:** OAUTH_ENABLED

**Notes:**
- Security consideration: enables automatic linking without confirmation
- Users can manually link from profile page regardless of this setting
- Only links accounts without existing passwords
- Set to `false` for more secure manual linking

**Source:** `src/lib/config.ts`, `docker-compose.yml`

---

### AUTH_ALLOW_OAUTH_REGISTRATION

**Description:** Allow a first-time OAuth/OIDC identity to create a new Caddy Proxy Manager user.

| Property | Value |
|----------|-------|
| **Type** | Boolean |
| **Required** | No |
| **Default** | `false` |
| **Environment** | All |

**Example:**
```bash
# OIDC-only self-registration
AUTH_ALLOW_SELF_REGISTRATION=false
AUTH_ALLOW_OAUTH_REGISTRATION=true
```

**Validation:** Must be `"true"` or `"false"` (case-sensitive)

**Related Variables:** `OAUTH_ENABLED`, `AUTH_ALLOW_SELF_REGISTRATION`, `OAUTH_ALLOW_AUTO_LINKING`

**Notes:**
- This flag is independent of email/password self-registration.
- When `false`, existing users and configured account-linking flows still work, but unknown OAuth identities cannot be auto-provisioned.
- Keep `AUTH_ALLOW_SELF_REGISTRATION=false` to permit onboarding only through OAuth/OIDC.
- OAuth-created users receive the safe default `user` role unless trusted role claims are explicitly enabled separately.

**Source:** `src/lib/config.ts`, `src/lib/auth-server.ts`, `docker-compose.yml`

---

## Rate Limiting

Login rate limiting is handled by Better Auth's built-in rate limiter. The legacy `LOGIN_*` variables are still used for the password change endpoint rate limiter only.

### AUTH_RATE_LIMIT_ENABLED

**Description:** Enable or disable Better Auth's built-in rate limiting for all auth endpoints (login, signup, session, etc.).

| Property | Value |
|----------|-------|
| **Type** | Boolean string |
| **Required** | No |
| **Default** | `true` (enabled unless set to `"false"`) |
| **Environment** | All |

**Example:**
```bash
AUTH_RATE_LIMIT_ENABLED=true
AUTH_RATE_LIMIT_ENABLED=false  # Not recommended
```

---

### AUTH_RATE_LIMIT_WINDOW

**Description:** Time window (in seconds) for the rate limit counter.

| Property | Value |
|----------|-------|
| **Type** | Number (seconds) |
| **Required** | No |
| **Default** | `60` |
| **Environment** | All |

**Example:**
```bash
AUTH_RATE_LIMIT_WINDOW=60    # 1 minute
AUTH_RATE_LIMIT_WINDOW=120   # 2 minutes
```

**Related Variables:** AUTH_RATE_LIMIT_MAX

---

### AUTH_RATE_LIMIT_MAX

**Description:** Maximum number of auth requests allowed per window before rate limiting kicks in.

| Property | Value |
|----------|-------|
| **Type** | Number |
| **Required** | No |
| **Default** | `5` |
| **Environment** | All |

**Example:**
```bash
AUTH_RATE_LIMIT_MAX=5
AUTH_RATE_LIMIT_MAX=10   # More lenient
AUTH_RATE_LIMIT_MAX=3    # More strict
```

**Related Variables:** AUTH_RATE_LIMIT_WINDOW

**Notes:**
- In-memory tracking (not suitable for multi-instance deployments)
- Applies to all auth endpoints (login, signup, session, etc.)
- After the window expires, the counter resets

**Source:** `src/lib/auth-server.ts`

---

### AUTH_TRUST_HOST

**Description:** Trust the incoming `Host` header for URL construction (callback URLs, etc.). Only enable behind reverse proxies that rewrite the `Host` header without setting `X-Forwarded-Host`.

| Property | Value |
|----------|-------|
| **Type** | Boolean string |
| **Required** | No |
| **Default** | `false` |
| **Environment** | All |

**Example:**
```bash
AUTH_TRUST_HOST=true   # Only if behind a proxy that rewrites Host
```

**Notes:**
- When `false` (default), Better Auth uses `BASE_URL` to construct callback URLs — this is the secure default
- Only set to `true` if your reverse proxy rewrites the `Host` header and does not set `X-Forwarded-Host`
- Setting to `true` in an exposed environment could allow Host header poisoning

---

### Legacy Variables (Password Change Rate Limiting)

The following variables are still used for the password change endpoint (`/api/user/change-password`) rate limiter:

| Variable | Description | Default |
|----------|-------------|---------|
| `LOGIN_MAX_ATTEMPTS` | Max failed password change attempts | `5` |
| `LOGIN_WINDOW_MS` | Time window in milliseconds | `300000` (5 min) |
| `LOGIN_BLOCK_MS` | Block duration in milliseconds | `900000` (15 min) |

---

## Instance Sync

Instance Sync allows you to run multiple Caddy Proxy Manager instances in a master/slave configuration for high availability or distributed deployments. Configuration can be set via environment variables for infrastructure-as-code workflows.

### INSTANCE_MODE

**Description:** Set the instance mode for multi-instance deployments.

| Property | Value |
|----------|-------|
| **Type** | String |
| **Required** | No |
| **Default** | `standalone` |
| **Values** | `standalone`, `master`, `slave` |
| **Environment** | Runtime |

**Usage:**
- Configure instance role at startup
- Infrastructure-as-code deployments
- Prevent runtime changes to instance mode

**Example:**
```bash
# Master instance (pushes configuration to slaves)
INSTANCE_MODE=master

# Slave instance (receives configuration from master)
INSTANCE_MODE=slave

# Standalone (default, independent operation)
INSTANCE_MODE=standalone
```

**Validation:** Must be one of: `standalone`, `master`, `slave`

**Related Variables:** INSTANCE_SYNC_TOKEN

**Notes:**
- Environment variable takes precedence over database setting
- When set via environment, the instance mode cannot be changed from the UI
- Master instances push proxy hosts, certificates, access lists, and settings to slaves
- Slave instances receive configuration from master and apply it locally

**Source:** `src/lib/instance-sync.ts`

---

### INSTANCE_SYNC_TOKEN

**Description:** Sync token for authentication between master and slave instances.

| Property | Value |
|----------|-------|
| **Type** | String (secret) |
| **Required** | If INSTANCE_MODE=slave |
| **Default** | None |
| **Environment** | Runtime |

**Usage:**
- Authenticate sync requests from master
- Secure inter-instance communication

**Example:**
```bash
# Generate a secure token (minimum 32 characters)
openssl rand -base64 32

# Set on slave instance
INSTANCE_SYNC_TOKEN="your-secure-32-character-minimum-token"
```

**Validation:** Minimum 32 characters when set via UI (environment variable is used as-is)

**Related Variables:** INSTANCE_MODE

**Notes:**
- **SENSITIVE** - keep secure, never commit to version control
- Environment variable takes precedence over database setting
- When set via environment, the token cannot be changed from the UI
- Must match the API token configured on the master for this slave
- Used for Bearer token authentication on `/api/instances/sync` endpoint
- Tokens stored in the database are encrypted at rest using `SESSION_SECRET`

**Source:** `src/lib/instance-sync.ts`

---

### INSTANCE_SLAVES

**Description:** Configure slave instances for the master to sync to via environment variable.

| Property | Value |
|----------|-------|
| **Type** | String (JSON array) |
| **Required** | No |
| **Default** | None |
| **Environment** | Runtime |

**Usage:**
- Configure slave instances at startup without using the UI
- Infrastructure-as-code deployments
- Docker Compose or Kubernetes configurations

**Example:**
```bash
# Single slave
INSTANCE_SLAVES='[{"name":"slave1","url":"http://slave:3000","token":"your-32-char-token-here"}]'

# Multiple slaves
INSTANCE_SLAVES='[{"name":"slave1","url":"http://slave1:3000","token":"your-sync-token-32chars-min"},{"name":"slave2","url":"http://slave2:3000","token":"your-sync-token-32chars-min"}]'
```

**Validation:** Must be valid JSON array of objects with `name`, `url`, and `token` fields

**Related Variables:** INSTANCE_MODE, INSTANCE_SYNC_INTERVAL

**Notes:**
- Only used when INSTANCE_MODE=master
- Each object requires: `name` (display name), `url` (slave base URL), `token` (sync token matching slave's INSTANCE_SYNC_TOKEN)
- Environment-configured slaves are synced alongside UI-configured slaves
- Sync results for env-configured slaves are logged to console (not stored in database)

**Source:** `src/lib/instance-sync.ts`

---

### INSTANCE_SYNC_INTERVAL

**Description:** Enable periodic background sync from master to slaves.

| Property | Value |
|----------|-------|
| **Type** | Number (seconds) |
| **Required** | No |
| **Default** | `0` (disabled) |
| **Environment** | Runtime |

**Usage:**
- Automatic periodic sync as fallback if push sync fails
- Ensure slaves stay in sync even after temporary network issues

**Example:**
```bash
# Sync every 60 seconds
INSTANCE_SYNC_INTERVAL=60

# Sync every 5 minutes
INSTANCE_SYNC_INTERVAL=300

# Disabled (default, relies on push-based sync only)
INSTANCE_SYNC_INTERVAL=0
```

**Validation:** Minimum 30 seconds if enabled (values below 30 are ignored)

**Related Variables:** INSTANCE_MODE, INSTANCE_SLAVES

**Notes:**
- Only active when INSTANCE_MODE=master
- Push-based sync still happens on every configuration change
- Periodic sync is a safety net for missed updates
- Set to 0 to disable and rely only on push-based sync

**Source:** `src/lib/instance-sync.ts`, `src/instrumentation.ts`

---

### INSTANCE_SYNC_ALLOW_HTTP

**Description:** Allow sync over HTTP (insecure). Required when slaves use HTTP URLs.

| Property | Value |
|----------|-------|
| **Type** | Boolean |
| **Required** | No |
| **Default** | `false` |
| **Environment** | Runtime |

**Usage:**
- Allow sync to slaves over HTTP instead of HTTPS
- Required for internal Docker networks without TLS
- **Security Warning:** Tokens are transmitted in plaintext over HTTP

**Example:**
```bash
# Allow HTTP sync (use only in trusted networks!)
INSTANCE_SYNC_ALLOW_HTTP=true

# Block HTTP sync (default, recommended for production)
INSTANCE_SYNC_ALLOW_HTTP=false
```

**Validation:** Must be "true" or "1" to enable

**Related Variables:** INSTANCE_SLAVES, INSTANCE_MODE

**Notes:**
- **SECURITY WARNING:** HTTP sync transmits authentication tokens in plaintext
- Only use in trusted networks (e.g., internal Docker networks, private VPCs)
- For production, always use HTTPS URLs for slave instances
- If not set and HTTP URLs are detected, sync will be blocked with an error message

**Source:** `src/lib/instance-sync.ts`

---

### INSTANCE_SYNC_MAX_BYTES

**Description:** Maximum allowed sync payload size (bytes).

| Property | Value |
|----------|-------|
| **Type** | Number (bytes) |
| **Required** | No |
| **Default** | `10485760` (10 MB) |
| **Environment** | Runtime |

**Usage:**
- Protect slave instances from oversized payloads
- Helps prevent accidental or malicious large sync requests

**Example:**
```bash
# 10 MB (default)
INSTANCE_SYNC_MAX_BYTES=10485760

# 5 MB
INSTANCE_SYNC_MAX_BYTES=5242880
```

**Validation:** Must be a positive integer

**Related Variables:** INSTANCE_MODE

**Notes:**
- Applies to `/api/instances/sync` on slave instances
- Payloads larger than the limit return HTTP 413

**Source:** `app/api/instances/sync/route.ts`

---

### INSTANCE_SYNC_RATE_MAX

**Description:** Maximum number of sync requests allowed per rate-limit window.

| Property | Value |
|----------|-------|
| **Type** | Number |
| **Required** | No |
| **Default** | `60` |
| **Environment** | Runtime |

**Usage:**
- Throttle sync requests to protect slave instances

**Example:**
```bash
# Allow up to 60 sync requests per window (default)
INSTANCE_SYNC_RATE_MAX=60

# More restrictive
INSTANCE_SYNC_RATE_MAX=10
```

**Validation:** Must be a positive integer

**Related Variables:** INSTANCE_SYNC_RATE_WINDOW_MS

**Notes:**
- Applies to `/api/instances/sync` on slave instances
- Returns HTTP 429 when exceeded

**Source:** `app/api/instances/sync/route.ts`

---

### INSTANCE_SYNC_RATE_WINDOW_MS

**Description:** Time window in milliseconds for sync rate limiting.

| Property | Value |
|----------|-------|
| **Type** | Number (milliseconds) |
| **Required** | No |
| **Default** | `60000` (60 seconds) |
| **Environment** | Runtime |

**Usage:**
- Controls the rate-limit window for sync requests

**Example:**
```bash
# 60 seconds (default)
INSTANCE_SYNC_RATE_WINDOW_MS=60000

# 5 minutes
INSTANCE_SYNC_RATE_WINDOW_MS=300000
```

**Validation:** Must be a positive integer

**Related Variables:** INSTANCE_SYNC_RATE_MAX

**Notes:**
- Applies to `/api/instances/sync` on slave instances

**Source:** `app/api/instances/sync/route.ts`

---

### Instance Sync Configuration Examples

#### Master Instance

```bash
# Master pushes configuration to slaves
INSTANCE_MODE=master

# Option 1: Configure slaves via environment variable
INSTANCE_SLAVES='[{"name":"slave1","url":"https://slave.example.com","token":"your-sync-token-32chars-min"}]'

# Option 2: Configure slaves via UI (no env var needed)
# Slave instances can be added in Settings → Instance Sync

# Optional: Enable periodic sync every 60 seconds
INSTANCE_SYNC_INTERVAL=60

# Only if using HTTP URLs (not recommended for production!)
# INSTANCE_SYNC_ALLOW_HTTP=true
```

#### Slave Instance

```bash
# Slave receives configuration from master
INSTANCE_MODE=slave
INSTANCE_SYNC_TOKEN="your-secure-32-character-minimum-token"
```

#### Docker Compose Multi-Instance Setup

```yaml
services:
  web-master:
    image: caddy-proxy-manager
    environment:
      INSTANCE_MODE: master
      # Configure slaves via environment variable (matching slave tokens)
      INSTANCE_SLAVES: '[{"name":"slave1","url":"http://web-slave-1:3000","token":"your-secure-32-character-minimum-token"},{"name":"slave2","url":"http://web-slave-2:3000","token":"your-secure-32-character-minimum-token"}]'
      # Optional: periodic sync every 60 seconds
      INSTANCE_SYNC_INTERVAL: "60"
      # Required for HTTP URLs (internal Docker network)
      INSTANCE_SYNC_ALLOW_HTTP: "true"
      # ... other env vars

  web-slave-1:
    image: caddy-proxy-manager
    environment:
      INSTANCE_MODE: slave
      INSTANCE_SYNC_TOKEN: "your-secure-32-character-minimum-token"
      # ... other env vars

  web-slave-2:
    image: caddy-proxy-manager
    environment:
      INSTANCE_MODE: slave
      INSTANCE_SYNC_TOKEN: "your-secure-32-character-minimum-token"
      # ... other env vars
```

**Notes:**
- All slaves must use the same sync token if they're managed by the same master (or different tokens if configured individually)
- The master can be configured with slaves via `INSTANCE_SLAVES` env var or via the UI
- Synced data includes: proxy hosts, certificates, access lists, and settings
- User accounts are NOT synced between instances
- Push-based sync happens automatically on every config change; periodic sync is a safety net
- **Security:** Use HTTPS URLs in production. HTTP is only safe within trusted networks (internal Docker networks, private VPCs)

---

## ClickHouse Analytics

Analytics data (traffic events, WAF events) is stored in ClickHouse — a columnar database optimised for fast aggregation queries. Data is automatically retained for 90 days via ClickHouse TTL; no manual cleanup is needed.

### CLICKHOUSE_PASSWORD

Password for the ClickHouse analytics database. **Required.**

Generate one:
```bash
openssl rand -base64 32
```

Example:
```bash
CLICKHOUSE_PASSWORD="your-secure-clickhouse-password"
```

**Important:** This password is shared between the `web` and `clickhouse` containers via Docker Compose. Changing it requires recreating both containers.

---

### CLICKHOUSE_URL

HTTP endpoint for the ClickHouse server.

| | |
|---|---|
| **Default** | `http://clickhouse:8123` |
| **Required** | No |

Only change this if you're running an external ClickHouse instance instead of the bundled container.

---

### CLICKHOUSE_USER

Username for ClickHouse authentication.

| | |
|---|---|
| **Default** | `cpm` |
| **Required** | No |

---

### CLICKHOUSE_DB

ClickHouse database name for analytics tables.

| | |
|---|---|
| **Default** | `analytics` |
| **Required** | No |

---

## Rootless Docker Operation

Run containers as non-root users for improved security. These are Docker **build arguments** that must be set before building the images.

### PUID (Web Service)

**Description:** User ID for web container process.

| Property | Value |
|----------|-------|
| **Type** | Number |
| **Required** | No |
| **Default** | `10001` |
| **Environment** | Docker build-time (ARG) |

**Usage:**
- Set non-root user ID for security
- Match host user for volume permissions

**Example:**
```bash
# In .env or docker-compose.yml
PUID=1000  # Your host user ID

# Find your UID
id -u
```

**Validation:** Must be positive integer

**Related Variables:**
- PGID (web service)
- PUID (caddy service - different default)

**Notes:**
- **Build-time argument** (requires rebuild to change: `docker compose up --build`)
- Default 10001 avoids system user conflicts
- Set to host UID for development to match volume permissions
- Separate from Caddy service which uses PUID=10000

**Source:** `docker-compose.yml:12`, `docker/web/Dockerfile`, `.env.example:38-45`

---

### PGID (Web Service)

**Description:** Group ID for web container process.

| Property | Value |
|----------|-------|
| **Type** | Number |
| **Required** | No |
| **Default** | `10001` |
| **Environment** | Docker build-time (ARG) |

**Usage:**
- Set non-root group ID for security
- Match host group for volume permissions

**Example:**
```bash
# In .env or docker-compose.yml
PGID=1000  # Your host group ID

# Find your GID
id -g
```

**Validation:** Must be positive integer

**Related Variables:**
- PUID (web service)
- PGID (caddy service)

**Notes:**
- **Build-time argument** (requires rebuild to change)
- Default 10001 avoids system group conflicts
- Usually set to same value as PUID

**Source:** `docker-compose.yml:13`, `docker/web/Dockerfile`

---

### PUID (Caddy Service)

**Description:** User ID for Caddy container process.

| Property | Value |
|----------|-------|
| **Type** | Number |
| **Required** | No |
| **Default** | `10000` |
| **Environment** | Docker build-time (ARG) |

**Usage:**
- Set non-root user ID for Caddy
- Different from web service for isolation

**Example:**
```bash
# Different PUID for Caddy vs web
PUID=10000  # Caddy (default)
# Web service uses PUID=10001
```

**Validation:** Must be positive integer

**Related Variables:**
- PGID (caddy service)
- PUID (web service - different default)

**Notes:**
- **Build-time argument** (requires rebuild to change)
- Separate from web service PUID (10000 vs 10001) for security isolation
- XDG variables use /config and /data directories
- Caddy config in /config, data in /data

**Source:** `docker-compose.yml:79`, `docker/caddy/Dockerfile`

---

### PGID (Caddy Service)

**Description:** Group ID for Caddy container process.

| Property | Value |
|----------|-------|
| **Type** | Number |
| **Required** | No |
| **Default** | `10000` |
| **Environment** | Docker build-time (ARG) |

**Usage:**
- Set non-root group ID for Caddy

**Example:**
```bash
PGID=10000  # Caddy (default)
```

**Validation:** Must be positive integer

**Related Variables:**
- PUID (caddy service)
- PGID (web service)

**Notes:**
- **Build-time argument** (requires rebuild to change)
- Separate from web service PGID
- Usually set to same value as PUID for caddy

**Source:** `docker-compose.yml:80`, `docker/caddy/Dockerfile`

---

### PRIMARY_DOMAIN

**Description:** Default domain for Caddy configuration.

| Property | Value |
|----------|-------|
| **Type** | String (domain) |
| **Required** | No |
| **Default** | `caddyproxymanager.com` |
| **Environment** | Runtime (Caddy service) |

**Usage:**
- Default domain in Caddy configuration
- Fallback domain for Caddyfile

**Example:**
```bash
PRIMARY_DOMAIN="proxy.example.com"
```

**Validation:** None

**Related Variables:** None

**Notes:**
- Used in initial Caddy configuration
- Can be overridden by proxy host configurations
- Set in Caddy service environment

**Source:** `docker-compose.yml:91`, `docker/caddy/Caddyfile`

---

## Internal/Build Variables

These variables are set automatically or only relevant during builds. You typically don't need to set them manually.

### NODE_ENV

**Description:** Node.js environment mode.

| Property | Value |
|----------|-------|
| **Type** | String |
| **Required** | No |
| **Default** | `production` (Docker), `development` (local) |
| **Values** | `development`, `production`, `test` |
| **Environment** | All |

**Usage:**
- Security validation (strict in production)
- Development features (default credentials allowed)
- Build optimization

**Example:**
```bash
NODE_ENV=production
NODE_ENV=development
```

**Notes:**
- Automatically set in Dockerfile to `production`
- Affects admin credential validation
- Development mode allows admin/admin credentials
- Production mode enforces strict password requirements

**Source:** `src/lib/config.ts:12-17`, `docker-compose.yml:19`, `docker/web/Dockerfile`

---

### NEXT_TELEMETRY_DISABLED

**Description:** Disable Next.js telemetry.

| Property | Value |
|----------|-------|
| **Type** | Boolean |
| **Required** | No |
| **Default** | `1` (disabled in Docker) |
| **Environment** | Build-time |

**Example:**
```bash
NEXT_TELEMETRY_DISABLED=1
```

**Notes:**
- Privacy consideration
- Set automatically in Dockerfile
- Disables Next.js anonymous usage data collection

**Source:** `docker/web/Dockerfile`

---

### PORT

**Description:** HTTP port for web service.

| Property | Value |
|----------|-------|
| **Type** | Number |
| **Required** | No |
| **Default** | `3000` |
| **Environment** | Runtime |

**Example:**
```bash
PORT=3000
```

**Notes:**
- Set automatically in Dockerfile
- Internal container port
- External port mapping in docker-compose.yml (ports: "3000:3000")
- Change requires Dockerfile modification

**Source:** `docker/web/Dockerfile`, `docker-compose.yml:16`

---

## Database-Persisted Settings

These settings are configured through the web UI **Settings page** and persisted in the database, **not** environment variables. They are listed here for completeness.

### General Settings

Configured via: Settings → General

- **primaryDomain**: Default domain for Caddy (string)
- **acmeEmail**: Email for Let's Encrypt ACME registration (string)

### DNS Provider Settings

Configured via: Settings → DNS Providers

- **defaultProvider**: The DNS provider used for ACME DNS-01 challenges by default (string)
- **providers**: Array of configured DNS providers, each with encrypted credentials

Supported providers: Cloudflare, Route 53, DigitalOcean, Duck DNS, Hetzner, Vultr, Porkbun, GoDaddy, Namecheap, OVH, IONOS, and Linode. See [[DNS Provider Configuration]] for setup guides.

### Authentik Settings

Configured via: Settings → Authentik (for Authentik Outpost integration)

- **outpostDomain**: Authentik outpost domain (string)
- **outpostUpstream**: Authentik outpost upstream URL (string)
- **authEndpoint**: (Optional) Auth endpoint override (string)

### Metrics Settings

Configured via: Settings → Metrics

- **enabled**: Enable Prometheus metrics (boolean)
- **port**: Metrics port (number, default 9090)

### Logging Settings

Configured via: Settings → Logging

- **enabled**: Enable access logging (boolean)
- **format**: Log format - "json" or "console" (string)

**Note:** These settings are **NOT** environment variables. Configure them through the web UI Settings page after installation. They are stored in the `settings` table in the SQLite database.

---

## Environment Variable Checklist

### Minimal Production Setup

```bash
# Required security variables
SESSION_SECRET="<32+ character random string>"
ADMIN_USERNAME="admin"
ADMIN_PASSWORD="<12+ chars, mixed case, numbers, special>"
CLICKHOUSE_PASSWORD="<random string, openssl rand -base64 32>"

# Recommended
BASE_URL="https://your-domain.com"
```

### Production with OAuth

```bash
# Required security
SESSION_SECRET="..."
ADMIN_USERNAME="..."
ADMIN_PASSWORD="..."
BASE_URL="https://your-domain.com"

# OAuth configuration
OAUTH_ENABLED=true
OAUTH_PROVIDER_NAME="Authentik"
OAUTH_CLIENT_ID="your-client-id"
OAUTH_CLIENT_SECRET="your-client-secret"
OAUTH_ISSUER="https://auth.example.com/application/o/app/"
```

### Custom Rate Limiting

```bash
# Required security
SESSION_SECRET="..."
ADMIN_USERNAME="..."
ADMIN_PASSWORD="..."

# Custom rate limiting
LOGIN_MAX_ATTEMPTS=10
LOGIN_WINDOW_MS=600000    # 10 minutes
LOGIN_BLOCK_MS=1800000    # 30 minutes
```

### Rootless Development

```bash
# Required security
SESSION_SECRET="..."
ADMIN_USERNAME="..."
ADMIN_PASSWORD="..."

# Rootless matching host user
PUID=1000  # Your host UID (find with: id -u)
PGID=1000  # Your host GID (find with: id -g)
```

**Note:** After setting PUID/PGID, rebuild containers: `docker compose up --build -d`

---

## Troubleshooting

### App Refuses to Start in Production

**Symptom:** `SESSION_SECRET is required in production`

**Solution:**
```bash
export SESSION_SECRET=$(openssl rand -base64 32)
```

Add to your `.env` file permanently.

---

### Password Validation Errors

**Symptom:** `ADMIN_PASSWORD must be at least 12 characters` or `must include uppercase`

**Solution:**

Ensure password meets ALL requirements:
- 12+ characters
- Uppercase (A-Z)
- Lowercase (a-z)
- Numbers (0-9)
- Special characters (!@#$%^&*)

Example: `your-strong-password`

---

### OAuth Redirect Mismatch

**Symptom:** `redirect_uri_mismatch` error during OAuth login

**Solution:**

1. Ensure `BASE_URL` matches public URL exactly:
   ```bash
   BASE_URL="https://proxy.example.com"  # No trailing slash
   ```

2. Configure OAuth provider redirect URI (check **Settings → OAuth Providers** for the exact URL):
   ```
   {BASE_URL}/api/auth/oauth2/callback/{provider-id}
   ```
   Example: `https://proxy.example.com/api/auth/oauth2/callback/authentik-QXV0aG`

3. Restart application after changing BASE_URL

---

### Permission Denied Errors (Docker Volumes)

**Symptom:** Cannot write to `/app/data` or volume mounts

**Solution:**

Set PUID/PGID to match host user:

```bash
# Find your IDs
id -u  # Your UID
id -g  # Your GID

# Set in .env
PUID=1000
PGID=1000

# Rebuild containers
docker compose down
docker compose up --build -d
```

---

### Caddy Connection Failed

**Symptom:** `Failed to connect to Caddy API`

**Solution:**

1. Check Caddy container is running:
   ```bash
   docker ps | grep caddy
   ```

2. Verify `CADDY_API_URL` is correct:
   ```bash
   # Default for Docker Compose
   CADDY_API_URL="http://caddy:2019"
   ```

3. Test connectivity from web container:
   ```bash
   docker exec caddy-proxy-manager-web wget -O- http://caddy:2019/config/
   ```

4. Ensure both containers are on same network (`caddy-network`)

---

### OAuth Discovery Fails

**Symptom:** Cannot auto-discover OAuth endpoints

**Solution:**

1. Verify OAUTH_ISSUER is correct and includes trailing slash if required:
   ```bash
   OAUTH_ISSUER="https://auth.example.com/application/o/app/"
   ```

2. Test discovery endpoint manually:
   ```bash
   curl https://auth.example.com/application/o/app/.well-known/openid-configuration
   ```

3. If discovery fails, manually set endpoints:
   ```bash
   OAUTH_AUTHORIZATION_URL="https://..."
   OAUTH_TOKEN_URL="https://..."
   OAUTH_USERINFO_URL="https://..."
   ```

---

## Related Documentation

- [[Installation Guide]] - Complete setup instructions
- [[Security Configuration]] - Production security best practices
- [[OAuth Authentication Setup]] - Provider-specific OAuth guides
- [[DNS Provider Configuration]] - DNS-01 challenge provider setup
- [[Rootless Docker Operation]] - Detailed PUID/PGID guide
- [[Troubleshooting]] - Common issues and solutions
