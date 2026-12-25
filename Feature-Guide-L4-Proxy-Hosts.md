# Feature Guide: L4 Proxy Hosts

> **Canonical reference:** This page is a summary. Full documentation lives in [documentation/l4-proxy-hosts.md](https://github.com/ingres-si/ingressi/blob/develop/documentation/l4-proxy-hosts.md).

## Key Capabilities

- **TCP and UDP stream proxying** with TLS SNI matching, PROXY protocol (v1/v2), load balancing, health checks, and geo blocking.
- **Shared ports across TCP and UDP:** A TCP and a UDP host can listen on the same port number simultaneously (e.g. `21116`).
- **Tabbed host workspace:** Manage hosts at `/l4-proxy-hosts/<id>` (Overview, Routing, Load balancing, Security, Advanced, History).
- **Automatic port management:** The `ingressi-l4-port-manager` sidecar manages Docker Compose port bindings and reconciles missing L4 ports if Caddy is recreated on its own.

## Related Documentation

- [L4 proxy hosts (canonical docs)](https://github.com/ingres-si/ingressi/blob/develop/documentation/l4-proxy-hosts.md)
- [[Feature Guide Proxy Hosts]] · [[Troubleshooting]]
