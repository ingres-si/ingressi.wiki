# Troubleshooting

When things don't work.

## Table of Contents

1. [Installation Issues](#installation-issues)
2. [Authentication Issues](#authentication-issues)
3. [Certificate Issues](#certificate-issues)
4. [OAuth Issues](#oauth-issues)
5. [Permission Issues](#permission-issues)
6. [Networking Issues](#networking-issues)
7. [Database Issues](#database-issues)
8. [Performance Issues](#performance-issues)
9. [Secret Decryption Issues](#secret-decryption-issues)

---

## Installation Issues

### Container Won't Start

**Symptom:** Container exits immediately after starting

**Solutions:**

1. **Check logs:**
   ```bash
   docker compose logs web
   docker compose logs caddy
   ```

2. **Common causes:**
   - Missing required environment variables
   - Port conflicts
   - Permission denied

3. **Verify environment variables:**
   ```bash
   docker compose config
   ```

4. **Check for port conflicts:**
   ```bash
   lsof -i :3000
   lsof -i :80
   lsof -i :443
   ```

---

### Database Migration Errors

**Symptom:** `Migration failed` or database errors on startup

**Solutions:**

**Option 1: Reset database** (deletes all data):
```bash
docker compose down
rm -rf data/caddy-proxy-manager.db*
docker compose up -d
```

**Option 2: Check permissions:**
```bash
ls -la data/
chmod 600 data/caddy-proxy-manager.db
```

**Option 3: Restore from backup:**
```bash
cp backup/caddy-proxy-manager.db data/
docker compose restart web
```

---

### Port Already in Use

**Symptom:** `Error: bind: address already in use`

**Solutions:**

1. **Find process using port:**
   ```bash
   # Port 3000
   lsof -i :3000

   # Port 80
   lsof -i :80

   # Port 443
   lsof -i :443
   ```

2. **Stop conflicting service:**
   ```bash
   sudo systemctl stop apache2  # or nginx, etc.
   ```

3. **Or change ports in docker-compose.yml:**
   ```yaml
   ports:
     - "8080:3000"  # Web UI on 8080
     - "8000:80"    # HTTP on 8000
     - "8443:443"   # HTTPS on 8443
   ```

---

## Authentication Issues

### App Refuses to Start: SESSION_SECRET Required

**Error:** `SESSION_SECRET is required in production`

**Solution:**

1. **Generate session secret:**
   ```bash
   openssl rand -base64 32
   ```

2. **Add to .env file:**
   ```bash
   SESSION_SECRET="your-generated-secret-here"
   ```

3. **Restart containers:**
   ```bash
   docker compose restart web
   ```

---

### Password Validation Failed

**Error:** `ADMIN_PASSWORD must be at least 12 characters` or `must include uppercase`

**Solution:**

Ensure password meets ALL requirements:
- 12+ characters
- Uppercase letters (A-Z)
- Lowercase letters (a-z)
- Numbers (0-9)
- Special characters (!@#$%^&*)

**Example valid password:**
```bash
ADMIN_PASSWORD="your-strong-password"
```

---

### Login Fails with Correct Credentials

**Symptom:** Can't log in even with correct username/password

**Solutions:**

1. **Check environment variables loaded:**
   ```bash
   docker compose exec web env | grep ADMIN
   ```

2. **Restart containers after .env changes:**
   ```bash
   docker compose restart web
   ```

3. **Verify password in database:**
   - Password is hashed, can't view directly
   - Reset via environment variable and restart

4. **Check for rate limiting:**
   - Wait 15 minutes if rate limited
   - Or restart: `docker compose restart web`

---

### Rate Limited

**Symptom:** `Too many failed login attempts`

**Solutions:**

**Option 1: Wait** (default 15 minutes)

**Option 2: Restart container** (clears in-memory rate limit):
```bash
docker compose restart web
```

**Option 3: Adjust rate limiting:**
```bash
# In .env
LOGIN_MAX_ATTEMPTS=10      # More attempts allowed
LOGIN_BLOCK_MS=300000      # Shorter block (5 min)
```

See [[Environment Variables Reference]].

---

## Certificate Issues

### Certificate Not Obtained

**Symptom:** HTTPS not working, shows Caddy default page

**Solutions:**

1. **Check Caddy logs:**
   ```bash
   docker compose logs caddy | grep -i acme
   docker compose logs caddy | grep -i certificate
   ```

2. **Verify DNS resolves:**
   ```bash
   dig +short your-domain.com
   # Should return your server's public IP
   ```

3. **Check ports accessible:**
   ```bash
   # From external machine
   nc -zv your-server-ip 80
   nc -zv your-server-ip 443
   ```

4. **Verify ACME email set:**
   - Settings → General → ACME Email

5. **Check Let's Encrypt rate limits:**
   - Visit [crt.sh](https://crt.sh)
   - Search for your domain
   - If 50+ certs/week, you're rate limited

---

### Certificate Validation Failed

**Error:** `Failed to obtain certificate`

**Common causes:**

1. **DNS not propagated:**
   - Wait up to 48 hours for DNS propagation
   - Verify: `nslookup your-domain.com`

2. **Firewall blocking:**
   - Check server firewall: `sudo ufw status`
   - Check cloud provider security groups

3. **Domain doesn't point to server:**
   - Verify IP: `dig +short your-domain.com`
   - Should match: `curl ifconfig.me`

4. **Cloudflare proxy enabled incorrectly:**
   - Disable Cloudflare proxy (orange cloud → gray cloud)
   - Or configure DNS-01 challenge

---

### Wildcard Certificate Fails

**Symptom:** Wildcard domain `*.example.com` doesn't get certificate

**Solution:**

Wildcard certificates **require DNS-01 challenge**:

1. Configure a DNS provider:
   - See [[DNS Provider Configuration]]

2. Verify configuration:
   - Settings → DNS Providers → provider configured and set as default

3. Check logs:
   ```bash
   docker compose logs caddy | grep -i dns
   ```

---

## OAuth Issues

### OAuth Redirect URI Mismatch

**Error:** `redirect_uri_mismatch`

**Solutions:**

1. **Verify BASE_URL:**
   ```bash
   # In .env
   BASE_URL="https://proxy.example.com"  # No trailing slash
   ```

2. **Configure redirect URI in OAuth provider:**
   ```
   {BASE_URL}/api/auth/oauth2/callback/{provider-id}
   ```
   The exact callback URL is shown in **Settings → OAuth Providers**.

3. **Restart after changes:**
   ```bash
   docker compose restart web
   ```

---

### OIDC Discovery Failed

**Error:** `Failed to discover OIDC endpoints`

**Solutions:**

1. **Test discovery endpoint:**
   ```bash
   curl https://auth.example.com/application/o/app/.well-known/openid-configuration
   ```

2. **Check trailing slash in OAUTH_ISSUER:**
   ```bash
   # Some providers require trailing slash
   OAUTH_ISSUER="https://auth.example.com/application/o/app/"
   ```

3. **Use manual endpoints if discovery fails:**
   ```bash
   OAUTH_AUTHORIZATION_URL="https://..."
   OAUTH_TOKEN_URL="https://..."
   OAUTH_USERINFO_URL="https://..."
   ```

---

### OAuth Login Button Not Showing

**Symptom:** OAuth login option doesn't appear on login page

**Solutions:**

1. **Verify OAUTH_ENABLED:**
   ```bash
   OAUTH_ENABLED=true  # Must be lowercase "true"
   ```

2. **Check all required variables:**
   ```bash
   OAUTH_CLIENT_ID="..."
   OAUTH_CLIENT_SECRET="..."
   OAUTH_ISSUER="..."
   ```

3. **Restart containers:**
   ```bash
   docker compose restart web
   ```

4. **Check logs:**
   ```bash
   docker compose logs web | grep -i oauth
   ```

---

## Permission Issues

### Docker Volumes vs Bind Mounts

**Important:** As of v1.0, Caddy Proxy Manager uses Docker named volumes by default instead of bind mounts.

**If you're experiencing permission issues:**

1. **Using default Docker volumes (recommended):** Permission issues should be rare with volumes as Docker handles permissions automatically.

2. **Switched to bind mounts (./data, ./caddy-data, etc.):** You need to ensure proper file ownership matches the container's PUID/PGID.

**Quick fix for bind mount permission issues:**
```bash
# Stop containers
docker compose down

# Fix ownership (use default container UIDs)
sudo chown -R 10001:10001 data/
sudo chown -R 10000:10000 caddy-data/ caddy-config/ caddy-logs/

# Or rebuild containers to match your user
PUID=$(id -u) PGID=$(id -g) docker compose up --build -d
sudo chown -R $(id -u):$(id -g) data/ caddy-data/ caddy-config/ caddy-logs/
```

**For detailed information** including:
- How to switch between volumes and bind mounts
- Step-by-step permission troubleshooting
- Migration guides
- Advanced ACL configurations

See: [[Rootless Docker Operation#docker-volumes-vs-bind-mounts]]

---

### Permission Denied on /app/data

**Error:** `EACCES: permission denied, open '/app/data/caddy-proxy-manager.db'`

**Solutions:**

**Option 1: Fix ownership:**
```bash
sudo chown -R 10001:10001 data/
docker compose restart web
```

**Option 2: Use rootless with your user:**
```bash
PUID=$(id -u) PGID=$(id -g) docker compose up --build -d
```

See [[Rootless Docker Operation]].

---

### Can't Edit Files on Host

**Symptom:** Permission denied when editing files in `data/` directory

**Solutions:**

**Option 1: Change PUID to your user** (recommended for dev):
```bash
PUID=$(id -u) PGID=$(id -g) docker compose up --build -d
```

**Option 2: Use sudo:**
```bash
sudo nano data/caddy-proxy-manager.db
```

**Option 3: Add yourself to group:**
```bash
sudo groupadd -g 10001 caddypm
sudo usermod -aG caddypm $(whoami)
# Log out and back in
sudo chgrp -R caddypm data/
sudo chmod -R g+rw data/
```

---

## Networking Issues

### Can't Connect to Caddy API

**Error:** `Failed to connect to Caddy API at http://caddy:2019`

**Solutions:**

1. **Check Caddy container running:**
   ```bash
   docker ps | grep caddy
   ```

2. **Verify network connectivity:**
   ```bash
   docker compose exec web wget -O- http://caddy:2019/config/
   ```

3. **Check CADDY_API_URL:**
   ```bash
   # In .env or docker-compose.yml
   CADDY_API_URL="http://caddy:2019"
   ```

4. **Verify same Docker network:**
   ```bash
   docker network inspect caddy-network
   ```

---

### 502 Bad Gateway

**Symptom:** Caddy returns 502 error for proxy host

**Solutions:**

1. **Check upstream service running:**
   ```bash
   curl http://upstream-host:port
   ```

2. **For Docker containers, verify network:**
   ```bash
   docker network inspect caddy-network
   ```

3. **Check container name correct:**
   ```bash
   docker ps --format "{{.Names}}"
   ```

4. **Use host.docker.internal for host services:**
   ```
   # macOS/Windows
   http://host.docker.internal:8080

   # Linux
   http://172.17.0.1:8080
   ```

5. **Check logs:**
   ```bash
   docker compose logs caddy | grep -i upstream
   ```

---

### WebSocket Connection Failed

**Symptom:** WebSocket connections fail through proxy

**Solutions:**

1. **Verify backend supports WebSocket**

2. **Add WebSocket headers:**
   ```
   Connection: {http.request.header.Connection}
   Upgrade: {http.request.header.Upgrade}
   ```

3. **Check for timeout issues:**
   - WebSocket connections are long-lived
   - May need timeout adjustments (future feature)

---

## Database Issues

### Database Locked

**Error:** `database is locked`

**Solutions:**

1. **Close all connections:**
   ```bash
   docker compose restart web
   ```

2. **Check for multiple instances:**
   ```bash
   docker ps | grep caddy-proxy-manager
   # Should see only 1 web container
   ```

3. **Remove lock file:**
   ```bash
   rm -f data/caddy-proxy-manager.db-wal
   rm -f data/caddy-proxy-manager.db-shm
   docker compose restart web
   ```

---

### Corrupted Database

**Symptom:** Database errors, data missing, crashes

**Solutions:**

**Option 1: Restore from backup:**
```bash
docker compose down
cp backup/caddy-proxy-manager.db data/
docker compose up -d
```

**Option 2: Export and recreate:**
```bash
# Export (if possible)
sqlite3 data/caddy-proxy-manager.db .dump > backup.sql

# Recreate
rm data/caddy-proxy-manager.db
docker compose up -d

# Import (manual process)
```

**Option 3: Start fresh:**
```bash
docker compose down
rm -rf data/
docker compose up -d
```

---

## Performance Issues

### Slow Response Times

**Solutions:**

1. **Check system resources:**
   ```bash
   docker stats
   ```

2. **Increase container resources:**
   ```yaml
   # docker-compose.yml
   services:
     web:
       deploy:
         resources:
           limits:
             memory: 1G
             cpus: '1.0'
   ```

3. **Check upstream performance:**
   - Test upstream directly
   - May be backend slowness

4. **Enable metrics for monitoring:**
   - Settings → Metrics → Enable

---

### High Memory Usage

**Solutions:**

1. **Check logs size:**
   ```bash
   docker compose logs --tail=100 web
   ```

2. **Limit log size:**
   ```yaml
   # docker-compose.yml
   services:
     web:
       logging:
         options:
           max-size: "10m"
           max-file: "3"
   ```

3. **Restart containers periodically:**
   ```bash
   docker compose restart
   ```

---

## Secret Decryption Issues

### HKDF Decryption Failed / Stored Token Can't Be Decrypted

**Error:**

```
[secret] HKDF decryption failed and legacy key grace period has expired. Re-encrypt this secret with the current key. Set LEGACY_KEY_CUTOFF_DATE=never to temporarily restore legacy key support.
```

Newer versions include the affected component in the message, for example:

```
[secret] Failed to decrypt stored secret for DNS provider "cloudflare" credential "api_token": ...
```

**What's happening:**

Sensitive values are stored in the database encrypted at rest (`enc:v1:` prefix) using AES-256-GCM with a key derived from `SESSION_SECRET`. If `SESSION_SECRET` changes — for example after your environment variables were reset, or you generated a new secret — previously stored values can no longer be decrypted.

**Data stored encrypted with `SESSION_SECRET`:**

- DNS provider credentials, e.g. the Cloudflare API token (**Settings → DNS Providers**) — used for DNS-01 challenges
- OAuth provider client ID / secret (**Settings → OAuth Providers**)
- Instance API tokens (**Instances**)
- Instance sync master token (**Settings → Instance Sync**)
- Imported certificate private keys (**Certificates**)

**Solutions:**

**Option 1: Re-enter the affected token/secret** (recommended)

Open the relevant settings page, re-enter the token/password field, and save. The value is re-encrypted with the current key. For example, if the error mentions a DNS provider credential:

1. Go to **Settings → DNS Providers**
2. Edit the provider named in the error (e.g. `cloudflare`)
3. Re-enter the API token (reset it with your DNS provider if needed)
4. Save

**Option 2: Restore the previous SESSION_SECRET**

If you still have the old value (e.g. in a backup of your `.env` file or compose config), restoring it makes all stored values decryptable again. Re-enter secrets afterwards if you want to rotate to a new secret.

**Option 3: `LEGACY_KEY_CUTOFF_DATE` (legacy-format secrets only)**

Secrets stored by older versions used a legacy key derivation. They are supported only until a cutoff date (default `2026-06-01`). If your `SESSION_SECRET` is **unchanged** but you see the grace-period error above, you can temporarily extend or disable the cutoff:

```bash
# In .env — ISO 8601 date, or "never" to disable entirely
LEGACY_KEY_CUTOFF_DATE=never
```

> **Note:** This does **not** help if `SESSION_SECRET` itself changed. The legacy key is also derived from `SESSION_SECRET`, so a changed secret breaks both keys. Use Option 1 or 2 instead.

**Find which stored values are encrypted:**

```bash
sqlite3 data/caddy-proxy-manager.db "SELECT key FROM settings WHERE value LIKE 'enc:v1:%';"
```

DNS provider credentials, the instance sync master token, and other settings live in the `settings` table; instance API tokens are in the `instances` table (`apiToken` column) and certificate private keys in the `certificates` table (`privateKeyPem` column).

See [[Environment Variables Reference]] for `SESSION_SECRET` and `LEGACY_KEY_CUTOFF_DATE` details.

---

## Getting Help

### Gathering Debug Information

When opening an issue, include:

1. **Error logs:**
   ```bash
   docker compose logs web > web-logs.txt
   docker compose logs caddy > caddy-logs.txt
   ```

2. **Environment info:**
   ```bash
   docker --version
   docker compose version
   uname -a
   ```

3. **Configuration (sanitized):**
   - Remove secrets (SESSION_SECRET, passwords, API tokens)
   - Include docker-compose.yml
   - Include relevant .env variables

4. **Steps to reproduce**

5. **Expected vs actual behavior**

---

### Useful Commands

**View logs:**
```bash
# Follow logs
docker compose logs -f web
docker compose logs -f caddy

# Last 100 lines
docker compose logs --tail=100 web

# Search logs
docker compose logs web | grep -i error
```

**Restart services:**
```bash
# Restart all
docker compose restart

# Restart specific service
docker compose restart web
docker compose restart caddy
```

**Container shell:**
```bash
# Web container
docker compose exec web sh

# Caddy container
docker compose exec caddy sh
```

**Check configuration:**
```bash
# Verify docker-compose config
docker compose config

# Check environment variables
docker compose exec web env
```

---

## Related Documentation

- [[Installation Guide]] - Setup help
- [[Environment Variables Reference]] - Configuration reference
- [[Security Configuration]] - Security issues
- [[OAuth Authentication Setup]] - OAuth troubleshooting
- [[Certificate Management]] - Certificate issues
- [[Rootless Docker Operation]] - Permission issues

---

**Still need help?** [Open an issue](https://github.com/fuomag9/caddy-proxy-manager/issues) with debug information.
