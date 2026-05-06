# Installation Guide

How to install and set up Caddy Proxy Manager.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Installation](#installation)
3. [Initial Configuration](#initial-configuration)
4. [First Login](#first-login)
5. [Updating](#updating)
6. [Uninstallation](#uninstallation)
7. [Docker Compose Customization](#docker-compose-customization)

---

## Prerequisites

You'll need:
- 64-bit Linux, macOS, or Windows with WSL2
- Docker 20.10+ and Docker Compose 2.0+
- 500MB disk space
- 512MB RAM (1GB recommended)
- Ports 80, 443, and 3000 available

Check your Docker install:
```bash
docker --version
docker compose version
```

Should show Docker 24.0.0+ and Docker Compose v2.20.0+.

---

## Installation

### Step 1: Clone the Repository

```bash
git clone https://github.com/fuomag9/caddy-proxy-manager.git
cd caddy-proxy-manager
```

### Step 2: Create Environment File

```bash
cp .env.example .env
```

### Step 3: Configure Environment Variables

Edit `.env` with secure credentials:

```bash
# Generate secure secrets
export SESSION_SECRET=$(openssl rand -base64 32)

# Set admin credentials
export ADMIN_USERNAME="admin"
export ADMIN_PASSWORD="your-strong-password"

# Optional: Set custom base URL
export BASE_URL="http://localhost:3000"
```

Alternatively, edit `.env` directly:

```bash
nano .env
# or
vi .env
```

**Required variables:**
- `SESSION_SECRET` - 32+ characters, generated with `openssl rand -base64 32`
- `ADMIN_USERNAME` - Admin login username
- `ADMIN_PASSWORD` - 12+ chars with uppercase, lowercase, numbers, and special characters

**Analytics (enabled by default):**

```bash
# Analytics (enabled by default)
COMPOSE_PROFILES=clickhouse
CLICKHOUSE_PASSWORD=$(openssl rand -base64 32)

# GeoIP updates (optional, for geo blocking — add alongside clickhouse)
# COMPOSE_PROFILES=clickhouse,geoipupdate
# GEOIPUPDATE_ACCOUNT_ID=your-account-id
# GEOIPUPDATE_LICENSE_KEY=your-license-key
```

ClickHouse is enabled via the `clickhouse` Docker Compose profile. Removing it from `COMPOSE_PROFILES` disables analytics. The web container starts normally either way — the Analytics page will show a banner when ClickHouse is not running.

See [[Environment Variables Reference]] for complete variable documentation.

### Step 4: Secure the Environment File

```bash
chmod 600 .env
```

This prevents other users from reading your secrets.

### Step 5: Start the Containers

```bash
docker compose up -d
```

This will:
1. Pull/build the images (first run takes 2-5 minutes)
2. Create Docker volumes for data persistence
3. Start the web and Caddy containers
4. Initialize the database
5. Create the admin user

### Step 6: Verify Containers are Running

```bash
docker ps
```

Expected output:
```
CONTAINER ID   IMAGE                                    STATUS
xxxxx          ghcr.io/fuomag9/...-web:latest          Up (healthy)
xxxxx          ghcr.io/fuomag9/...-caddy:latest        Up (healthy)
```

Check logs if containers aren't healthy:

```bash
docker compose logs web
docker compose logs caddy
```

---

## Initial Configuration

### Access the Web UI

Open your browser and navigate to:

```
http://localhost:3000/login
```

If you set a custom `BASE_URL`, use that instead.

### First Login

1. Enter your admin credentials:
   - Username: Value from `ADMIN_USERNAME`
   - Password: Value from `ADMIN_PASSWORD`

2. Click "Sign in"

3. You should be redirected to the dashboard

### Change Password (Recommended)

After first login, change your password from the profile page:

1. Click the user icon in the top right
2. Select "Profile"
3. Update your password
4. Save changes

### Configure Settings

Navigate to Settings to configure:

1. **General Settings**
   - Primary domain for Caddy
   - ACME email for Let's Encrypt

2. **DNS Providers (Optional)**
   - Configure DNS-01 challenge providers for wildcard certs
   - See [[DNS Provider Configuration]] for details

3. **Metrics (Optional)**
   - Enable Prometheus metrics
   - Set metrics port (default 9090)

4. **Logging (Optional)**
   - Enable access logging
   - Choose log format (json/console)

---

## First Login

### Default Credentials (Development Only)

If you're running in development mode (`NODE_ENV=development`):
- Username: `admin`
- Password: `admin`

**Note:** These defaults are **blocked in production** for security.

### Production Login

Use the credentials you set in the `.env` file:
- Username: Value of `ADMIN_USERNAME`
- Password: Value of `ADMIN_PASSWORD`

### Troubleshooting Login Issues

**Invalid credentials:**
- Verify `.env` file has correct values
- Check docker logs: `docker compose logs web`
- Ensure containers restarted after changing `.env`

**Rate limited:**
- Wait 15 minutes (default block duration)
- Or restart containers: `docker compose restart web`

**Page won't load:**
- Check containers are running: `docker ps`
- Verify port 3000 is not in use: `lsof -i :3000`
- Check firewall settings

---

## Updating

### Update to Latest Version

```bash
cd caddy-proxy-manager
git pull
docker compose pull
docker compose up -d
```

This will:
1. Pull latest code changes
2. Download new Docker images
3. Restart containers with new versions
4. Run database migrations automatically

### Update with Rebuild

If there are Dockerfile changes:

```bash
cd caddy-proxy-manager
git pull
docker compose up --build -d
```

### Verify Update

```bash
docker compose logs web | grep "version"
```

### Rollback (if needed)

```bash
git checkout <previous-commit>
docker compose up --build -d
```

---

## Uninstallation

### Stop and Remove Containers

```bash
cd caddy-proxy-manager
docker compose down
```

### Remove Volumes (Deletes All Data)

**Warning:** This deletes all proxy configurations, certificates, and database.

```bash
docker compose down -v
```

### Remove Images

```bash
docker rmi ghcr.io/fuomag9/caddy-proxy-manager-web:latest
docker rmi ghcr.io/fuomag9/caddy-proxy-manager-caddy:latest
```

### Remove Data Directories

```bash
rm -rf data caddy-data caddy-config caddy-logs
```

### Remove Repository

```bash
cd ..
rm -rf caddy-proxy-manager
```

---

## Docker Compose Customization

### Docker Compose Profiles

Optional components are controlled via Docker Compose profiles set in the `COMPOSE_PROFILES` environment variable:

| Profile | What it starts | Notes |
|---------|---------------|-------|
| `clickhouse` | ClickHouse analytics database | Enabled by default in `.env.example` |
| `geoipupdate` | GeoIP database updater | Required for geo blocking by country/ASN |

To enable multiple profiles, separate them with a comma:

```env
COMPOSE_PROFILES=clickhouse,geoipupdate
```

To disable a profile, remove it from `COMPOSE_PROFILES`. The rest of the stack (web and Caddy containers) starts normally regardless of which profiles are active.

---

### Custom Ports

Edit `docker-compose.yml` to change ports:

```yaml
services:
  web:
    ports:
      - "8080:3000"  # Change external port to 8080

  caddy:
    ports:
      - "8000:80"    # HTTP on port 8000
      - "8443:443"   # HTTPS on port 8443
```

### Custom Volume Paths

```yaml
services:
  web:
    volumes:
      - /custom/path/data:/app/data

  caddy:
    volumes:
      - /custom/path/caddy-data:/data
      - /custom/path/caddy-config:/config
```

### Rootless Operation

To run as your host user (avoid permission issues):

```bash
# Add to .env
PUID=1000  # Your UID (find with: id -u)
PGID=1000  # Your GID (find with: id -g)

# Rebuild containers
docker compose up --build -d
```

See [[Rootless Docker Operation]] for detailed guide.

### Expose Metrics

Uncomment in `docker-compose.yml`:

```yaml
services:
  caddy:
    ports:
      - "80:80"
      - "443:443"
      - "9090:9090"  # Metrics endpoint
```

Then enable metrics in Settings page.

### External Caddy Instance

To use external Caddy (not recommended):

```yaml
services:
  web:
    environment:
      CADDY_API_URL: "http://your-caddy-host:2019"
    # Remove depends_on for caddy

  # Remove or comment out caddy service
```

### Network Configuration

To use existing Docker network:

```yaml
networks:
  caddy-network:
    external: true
    name: your-existing-network
```

### Build from Source

```yaml
services:
  web:
    build:
      context: .
      dockerfile: docker/web/Dockerfile
    # Remove 'image' line to always build locally
```

---

## Next Steps

After installation:

1. **Configure a DNS Provider (Optional)**
   - See [[DNS Provider Configuration]]
   - Required for wildcard certificates
   - Supports Cloudflare, Route 53, DigitalOcean, Hetzner, and 8 more

2. **Set up OAuth (Optional)**
   - See [[OAuth Authentication Setup]]
   - Configure SSO with Authentik, Keycloak, etc.

3. **Create Your First Proxy Host**
   - See [[Feature Guide Proxy Hosts]]
   - Configure reverse proxy to your services

4. **Review Security Settings**
   - See [[Security Configuration]]
   - Production security best practices

5. **Enable Audit Logging**
   - Navigate to Settings → Logging
   - Enable access logs for debugging

---

## Troubleshooting

### Container Won't Start

**Check logs:**
```bash
docker compose logs web
docker compose logs caddy
```

**Common issues:**
- Missing required environment variables
- Port conflicts (80, 443, 3000 in use)
- Permission denied (try rootless mode)

### Database Migration Errors

**Reset database (deletes all data):**
```bash
docker compose down
rm -rf data/caddy-proxy-manager.db*
docker compose up -d
```

### Permission Denied Errors

**Solution:**
Set PUID/PGID to match your host user:
```bash
PUID=1000 PGID=1000 docker compose up --build -d
```

See [[Troubleshooting]] for more solutions.

---

## Related Documentation

- [[Environment Variables Reference]] - All configuration variables
- [[Security Configuration]] - Production security
- [[Rootless Docker Operation]] - Non-root containers
- [[Troubleshooting]] - Common issues
