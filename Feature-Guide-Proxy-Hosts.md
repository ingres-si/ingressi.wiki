# Feature Guide: Proxy Hosts

Create and manage reverse proxies handled by Caddy.

## Table of Contents

1. [What Proxy Hosts Do](#what-proxy-hosts-do)
2. [Create a Proxy Host](#create-a-proxy-host)
3. [Domains and Upstreams](#domains-and-upstreams)
4. [List View Search and Pagination](#list-view-search-and-pagination)
5. [Advanced Features](#advanced-features)
6. [Examples](#examples)
7. [Troubleshooting](#troubleshooting)

---

## What Proxy Hosts Do

A proxy host maps public domain(s) to one or more upstream services.

Common uses:
- Expose internal apps at public domains
- Terminate HTTPS automatically with Caddy-managed ACME certs
- Add HTTP basic auth via access lists
- Enforce geo-based allow/block rules
- Load balance across multiple upstreams

---

## Create a Proxy Host

1. Open **Proxy Hosts** in the sidebar.
2. Click **Create Host**.
3. Configure at minimum:
   - **Name**
   - **Domains** (one per line or comma-separated)
   - **Upstreams** (one per line)
4. Optional: choose a custom imported certificate or an access list.
5. Click **Create**.

By default, a new host is created with Caddy-managed certificate handling.

---

## Domains and Upstreams

### Domains

You can define one or multiple domains per host.

Examples:
```
app.example.com
api.example.com
```

Wildcard example (requires DNS-01):
```
*.example.com
```

### Upstreams

You can define one or multiple upstream targets.

Examples:
```
http://app:8080
http://app2:8080
https://backend.internal:8443
```

When multiple upstreams are defined, enable **Load Balancer** to control selection and health behavior.

---

## List View Search and Pagination

The Proxy Hosts page uses server-side filtering and pagination.

- Search is available at the top of the page
- Search matches host name, domains, and upstream values
- Results are paged on the server
- Default page size: `25`
- URL params are used (`?search=...&page=N`) so links are shareable

Actions available from the list:
- Enable/disable host
- Duplicate host
- Edit host
- Delete host

---

## Advanced Features

### Load Balancer

Enable **Load Balancer** in the host dialog to configure:
- Policy: `random`, `round_robin`, `least_conn`, `ip_hash`, `first`, `header`, `cookie`, `uri_hash`
- Retry behavior: try duration, try interval, max retries
- Active health checks: URI, port, interval, timeout, expected status/body
- Passive health checks: fail duration, max fails, unhealthy status codes, unhealthy latency

### DNS Controls

Two DNS-related options are available per host:
- **DNS Resolver**: set explicit resolver(s), optional fallback resolver(s), and timeout
- **Upstream DNS Resolution**: override pinning behavior (`ipv4`, `ipv6`, `both`) when upstream hostnames are resolved on apply

### Forward Auth Portal

Enable the built-in forward auth to protect a host with CPM's login portal. Choose which users and/or groups may access the host. No external IdP required.

See [[Feature Guide Forward Auth]] for full setup.

### Authentik Integration

Per-host Authentik forward-auth settings can be enabled for protected routes, including copied identity headers and trusted proxies.

### Generic Forward Auth (Authelia etc.)

Protect a host through any forward-auth server with an Authelia preset, including the split browser vs API pattern: browser requests are redirected to the auth portal, API clients and WebSocket handshakes can get a plain 401, and requests carrying a bypass header (e.g. `X-Api-Key`) skip forward auth so the upstream can enforce its own API keys.

See [[Feature Guide Forward Auth]] for full setup.

### Location Rules

Add path-based routing rules to send different URL paths to different upstreams. For example, `/api/*` to one backend and `/ws/*` to another. Each rule specifies a path prefix and one or more upstream targets.

### mTLS RBAC

When mTLS is enabled, you can add path-based access rules that restrict which client certificates (by role or individually) can reach specific URL paths.

See [[Feature Guide mTLS RBAC]] for full setup.

### WAF (Web Application Firewall)

Enable the WAF per host in the host dialog. Three options:

- **Disabled** — WAF off for this host, regardless of global setting
- **Global** — use the global WAF settings (default)
- **Custom** — override with host-specific WAF settings (enable/disable, OWASP CRS, custom directives)

Custom mode also supports per-host rule suppression. Events from this host appear in **WAF → Events** filtered by host.

See [[Feature Guide WAF]] for full WAF setup.

### Geo Blocking

Configure allow/block rules by:
- Country
- Continent
- ASN
- CIDR
- IP

See [[Feature Guide Geo Blocking]] for full setup and rule strategy.

### Custom JSON Overrides

Advanced users can supply:
- **Custom Pre-Handlers (JSON)**
- **Custom Reverse Proxy (JSON)**

These are merged into generated Caddy configuration for edge cases.

### Host State and TLS Flags

Per-host options include:
- Enable/pause host
- Include HSTS subdomains
- Skip upstream HTTPS hostname validation (for specific self-signed/private PKI cases)

---

## Examples

### Example 1: Single upstream app

```
Domains:
  app.example.com
Upstreams:
  http://app:3000
```

### Example 2: Multi-upstream with round robin

```
Domains:
  api.example.com
Upstreams:
  http://api-1:8080
  http://api-2:8080
Load balancer:
  enabled=true
  policy=round_robin
```

### Example 3: Wildcard host

```
Domains:
  *.example.com
Upstreams:
  http://tenant-router:3000
```

Requires DNS-01 challenge support. See [[Cloudflare DNS Configuration]].

---

## Troubleshooting

### 502 Bad Gateway

Checks:
1. Validate upstream is reachable from Caddy network
2. Confirm container/service name and port
3. Review Caddy logs:
   ```bash
   docker compose logs caddy | grep -i upstream
   ```

### Certificate not issued

Checks:
1. Domain resolves to your server
2. Ports `80`/`443` are reachable (unless using DNS-01)
3. ACME email configured in Settings
4. Inspect ACME logs:
   ```bash
   docker compose logs caddy | grep -i acme
   ```

### Search results look stale

The list is server-rendered from URL params. If needed, clear search input and confirm `search` is removed from the URL.

---

## Related Documentation

- [[Certificate Management]]
- [[Feature Guide Access Lists]]
- [[Feature Guide Geo Blocking]]
- [[Cloudflare DNS Configuration]]
- [[Troubleshooting]]

---

**Need help?** [Open an issue](https://github.com/fuomag9/caddy-proxy-manager/issues) with your host configuration and relevant logs.
