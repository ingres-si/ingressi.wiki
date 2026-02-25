# Feature Guide: Proxy Hosts

Creating and managing reverse proxies in Caddy Proxy Manager.

## Table of Contents

1. [What Proxy Hosts Do](#what-proxy-hosts-do)
2. [Creating a Proxy Host](#creating-a-proxy-host)
3. [Domain Configuration](#domain-configuration)
4. [Upstream Configuration](#upstream-configuration)
5. [Custom Headers](#custom-headers)
6. [Geo Blocking](#geo-blocking)
7. [Advanced Features](#advanced-features)
8. [Examples](#examples)

---

## What Proxy Hosts Do

Forward traffic from a public domain to your internal services. Typical uses:
- Expose internal apps to the internet
- Add HTTPS to HTTP-only services
- Inject custom headers
- Eventually: load balance across backends (planned)

---

## Creating a Proxy Host

### Step 1: Navigate to Proxy Hosts

1. Log in to Caddy Proxy Manager
2. Click "Proxy Hosts" in the navigation menu
3. Click "Add Proxy Host" button

### Step 2: Configure Domain

**Domain name:**
- Single domain: `app.example.com`
- Wildcard: `*.example.com`
- Multiple domains: Create separate proxy hosts

**Requirements:**
- Domain must resolve to your server's IP
- Ports 80/443 must be accessible (unless using DNS-01)

### Step 3: Configure Upstream

**Upstream URL:**
- Format: `http://hostname:port` or `https://hostname:port`
- Examples:
  - `http://192.168.1.100:8080`
  - `http://docker-container-name:3000`
  - `https://backend.internal:443`

### Step 4: Save

Click "Save" to create the proxy host.

Caddy will:
1. Update configuration
2. Request SSL certificate (if needed)
3. Start proxying traffic

---

## Domain Configuration

### Single Domain

**Example:** `app.example.com`

```
Domain: app.example.com
Upstream: http://192.168.1.50:8080
```

### Wildcard Domain

**Example:** `*.example.com` (requires DNS-01)

```
Domain: *.example.com
Upstream: http://192.168.1.50:8080
```

Matches:
- `api.example.com`
- `dashboard.example.com`
- `anything.example.com`

Does NOT match:
- `example.com` (root domain)
- `sub.api.example.com` (nested subdomain)

See [[Certificate Management]] and [[Cloudflare DNS Configuration]].

### Multiple Domains

Create separate proxy hosts for each domain:

**Proxy Host 1:**
- Domain: `app.example.com`
- Upstream: `http://service1:8080`

**Proxy Host 2:**
- Domain: `api.example.com`
- Upstream: `http://service2:3000`

---

## Upstream Configuration

### Internal Services

**Docker container by name:**
```
http://container-name:8080
```

**Requirements:**
- Containers on same Docker network (`caddy-network`)
- Use container name, not localhost

**Host machine service:**
```
http://host.docker.internal:8080  # macOS/Windows
http://172.17.0.1:8080            # Linux
```

### External Services

**Public API:**
```
https://api.external-service.com
```

**Internal network:**
```
http://192.168.1.100:3000
```

### HTTPS Upstreams

If backend uses HTTPS:

```
https://backend.internal:443
```

**Notes:**
- Caddy validates upstream certificates by default
- For self-signed certs, see advanced configuration

---

## Custom Headers

### Adding Headers

Custom headers are sent to the upstream service.

**Common headers:**

**X-Real-IP:**
```
Name: X-Real-IP
Value: {http.request.remote.host}
```

**X-Forwarded-For:**
```
Name: X-Forwarded-For
Value: {http.request.remote.host}
```

**X-Forwarded-Proto:**
```
Name: X-Forwarded-Proto
Value: {http.request.scheme}
```

**X-Forwarded-Host:**
```
Name: X-Forwarded-Host
Value: {http.request.host}
```

### Caddy Placeholders

Use Caddy placeholders for dynamic values:

- `{http.request.remote.host}` - Client IP
- `{http.request.scheme}` - http or https
- `{http.request.host}` - Request hostname
- `{http.request.uri}` - Request URI
- `{http.request.header.HeaderName}` - Request header value

Full list: [Caddy Placeholders](https://caddyserver.com/docs/caddyfile/concepts#placeholders)

### Header Examples

**Pass client IP:**
```yaml
X-Real-IP: {http.request.remote.host}
X-Forwarded-For: {http.request.remote.host}
```

**Pass protocol:**
```yaml
X-Forwarded-Proto: {http.request.scheme}
```

**Custom authentication:**
```yaml
X-API-Key: your-api-key
Authorization: Bearer your-bearer-token
```

---

## Geo Blocking

Geo blocking lets you restrict or allow traffic to a proxy host based on the visitor's location or network. Rules are evaluated per-request before the request reaches your upstream.

**Requires:** MaxMind GeoLite2 databases. See [[Feature Guide Geo Blocking]] for setup.

### Enable geo blocking

In the proxy host editor, scroll to the **Geo Blocking** section and enable the toggle.

### Rule types

| Type | Example | Requires |
|------|---------|---------|
| Country | `DE` | Country DB |
| Continent | `EU` | Country DB |
| ASN | `24940` | ASN DB |
| CIDR | `91.98.150.0/24` | — |
| IP | `91.98.150.103` | — |

### Allow vs. Block

Each rule is either a **block** rule or an **allow** rule. Allow rules take precedence — use them to punch exceptions through a broad block rule.

**Example: Block all of Europe, except a specific IP**
1. Add rule: Block → Continent → `EU`
2. Add rule: Allow → IP → `1.2.3.4`

Visitors from Europe get 403, except `1.2.3.4` which passes through.

For full details, see [[Feature Guide Geo Blocking]].

---

## Advanced Features

### WebSocket Support

WebSockets are supported automatically by Caddy.

**No special configuration needed** for most applications.

**If issues occur:**
- Verify upstream supports WebSocket
- Check for proxy timeout settings
- Ensure proper headers are passed

### Health Checks

Caddy automatically marks unhealthy upstreams as unavailable.

**Current status:**
- Not configurable via UI yet
- Planned for future release

### Load Balancing

**Coming soon** - upstream pools with multiple backends.

**Current workaround:**
- Use external load balancer
- Or configure multiple proxy hosts

### Request/Response Manipulation

**Current limitation:**
- Only request header manipulation supported
- Response headers via future update

---

## Examples

### Example 1: Basic Web Application

**Scenario:** Expose internal web app on port 8080

**Configuration:**
```
Domain: app.example.com
Upstream: http://192.168.1.50:8080
```

**Result:**
- `https://app.example.com` → `http://192.168.1.50:8080`
- Auto HTTPS certificate
- All traffic encrypted in transit

---

### Example 2: Docker Container

**Scenario:** Proxy to Docker container

**Configuration:**
```
Domain: dashboard.example.com
Upstream: http://grafana:3000
```

**Requirements:**
- Grafana container on `caddy-network`
- Container name is `grafana`

**docker-compose.yml excerpt:**
```yaml
services:
  grafana:
    image: grafana/grafana
    container_name: grafana
    networks:
      - caddy-network
    ports:
      - "3000:3000"  # Optional, not required for proxy

networks:
  caddy-network:
    external: true
```

---

### Example 3: API with Custom Headers

**Scenario:** Internal API requiring authentication header

**Configuration:**
```
Domain: api.example.com
Upstream: http://api-backend:8000

Custom Headers:
  X-API-Key: your-api-key
  X-Forwarded-For: {http.request.remote.host}
  X-Forwarded-Proto: {http.request.scheme}
```

**Result:**
- API receives authentication header automatically
- Client IP passed to backend
- Protocol (http/https) passed to backend

---

### Example 4: HTTPS Backend

**Scenario:** Proxy to backend using HTTPS

**Configuration:**
```
Domain: secure.example.com
Upstream: https://backend.internal:8443
```

**Notes:**
- Caddy validates backend certificate
- For self-signed certs, additional config needed

---

### Example 5: Wildcard Domain

**Scenario:** Single proxy for all subdomains

**Requirements:**
- Cloudflare DNS-01 configured
- See [[Cloudflare DNS Configuration]]

**Configuration:**
```
Domain: *.example.com
Upstream: http://multi-tenant-app:3000
```

**Result:**
- `https://customer1.example.com` → proxied
- `https://customer2.example.com` → proxied
- `https://anyname.example.com` → proxied

**Backend handling:**
Backend application must handle subdomain routing internally.

---

## Common Issues

### Domain Not Resolving

**Symptom:** Can't access domain

**Solution:**
1. Verify DNS: `dig +short app.example.com`
2. Should return your server's public IP
3. Wait for DNS propagation (up to 48 hours)

---

### Certificate Not Obtained

**Symptom:** HTTPS not working

**Solution:**
1. Check Caddy logs: `docker compose logs caddy | grep -i acme`
2. Verify ports 80/443 accessible
3. Check ACME email configured
4. See [[Certificate Management]]

---

### 502 Bad Gateway

**Symptom:** Caddy returns 502 error

**Cause:** Upstream not accessible

**Solution:**
1. Verify upstream is running:
   ```bash
   curl http://upstream-host:port
   ```

2. Check Docker network:
   ```bash
   docker network inspect caddy-network
   ```

3. Verify container name correct
4. Check Caddy logs:
   ```bash
   docker compose logs caddy | grep -i upstream
   ```

---

### WebSocket Connection Failed

**Symptom:** WebSocket connections fail

**Solution:**
1. Verify backend supports WebSocket
2. Check for proxy timeouts
3. Ensure proper headers passed:
   ```
   Connection: {http.request.header.Connection}
   Upgrade: {http.request.header.Upgrade}
   ```

---

## Related Documentation

- [[Certificate Management]] - HTTPS certificates
- [[Cloudflare DNS Configuration]] - Wildcard domains
- [[Environment Variables Reference]] - Configuration
- [[Troubleshooting]] - Common issues

---

**Need help?** [Open an issue](https://github.com/fuomag9/caddy-proxy-manager/issues) with your proxy host configuration.
