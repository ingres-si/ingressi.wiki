# Feature Guide: Proxy Hosts

> **Canonical references:**
> - **[documentation/proxy-hosts.md](https://github.com/ingres-si/ingressi/blob/develop/documentation/proxy-hosts.md)** — host list, grouping by tag, upstream health
> - **[documentation/proxy-host-editor.md](https://github.com/ingres-si/ingressi/blob/develop/documentation/proxy-host-editor.md)** — tabbed editor, review/save bar, preview API
> - **[documentation/host-tags.md](https://github.com/ingres-si/ingressi/blob/develop/documentation/host-tags.md)** — tags and role scoping
> - **[documentation/settings.md](https://github.com/ingres-si/ingressi/blob/develop/documentation/settings.md)** — Host defaults, PROXY protocol, global response headers, and Variables/Secrets

## Key Capabilities

- **Tabbed host workspace** (`/proxy-hosts/<id>`): Overview, Routing, Security, Access, Certificate, Headers, Advanced, and History — with a bottom diff/review/save bar.
- **Upstreams & load balancing:** Multiple upstreams, 8 policies, retries, active and passive health checks, and upstream DNS pinning.
- **Path-based routes:** Route paths to their own upstreams (or inherit the host's), strip path prefixes, and attach per-path request/response headers.
- **Headers & Variables/Secrets:** Set custom host and per-path request/response headers (no raw JSON required), and reference reusable plaintext variables (`{{var.NAME}}`) and AES-256-GCM encrypted secrets (`{{secret.NAME}}`) defined under **Settings → Variables and secrets**.
- **Global defaults:** **Host defaults** provides PROXY protocol v1/v2 (`PROXY protocol from`) on ports 80/443, global response headers (e.g. removing `Server` and `Via`), trusted proxies, and fallback error pages.
- **Grouping by tag:** Sort by name and group hosts by tag in the list (configurable default in **Profile → Interface**).
- **WebSockets:** Always proxied automatically without a per-host toggle; WAF inspects upgrade requests.

## Related Documentation

- [Proxy host editor (canonical docs)](https://github.com/ingres-si/ingressi/blob/develop/documentation/proxy-host-editor.md)
- [[Certificate Management]] · [[Feature Guide WAF]] · [[Feature Guide Access Lists]] · [[Feature Guide L4 Proxy Hosts]]
