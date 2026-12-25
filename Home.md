# Ingressi Wiki

Operational guides and setup walkthroughs for **Ingressi** (formerly Caddy Proxy Manager), a self-hosted reverse proxy built on [Caddy](https://caddyserver.com/).

> **Canonical documentation:** The complete, versioned reference documentation lives directly in the main repository under [`documentation/`](https://github.com/ingres-si/ingressi/tree/develop/documentation) and [`ee/docs/`](https://github.com/ingres-si/ingressi/tree/develop/ee/docs), and on the website at [ingres.si/docs](https://ingres.si/docs/). This wiki hosts step-by-step operational guides and short portal pages pointing to the canonical docs.

## Operational Guides (maintained here)

- **[[Installation Guide]]** — Install Ingressi with Docker Compose, optional PostgreSQL 19, GeoIP, and signed image verification
- **[[DNS Provider Configuration]]** — Configure DNS-01 across all 24 supported providers (Cloudflare, Route 53, Hetzner, DigitalOcean, Bunny, INWX, PowerDNS, RFC2136, and more)
- **[[OAuth Authentication Setup]]** — Step-by-step OIDC setup for Authentik, Keycloak, Auth0, Okta, Microsoft Entra ID, and Google
- **[[Rootless Docker Operation]]** — Run containers as non-root UID/GID (`10000`/`10001`), bind-mount permissions, and `caddy-logs` hygiene
- **[[Troubleshooting]]** — Diagnose startup failures, TLS issuance errors, PostgreSQL 17→19 upgrades, WAF logs, forward auth, and sync issues
- **[[Contributing Development]]** — Local development with Bun, dual SQLite + PostgreSQL tests, schema generation, and PR workflow

## Canonical Documentation (in the repository)

### Installing and Running
- [Configuration reference](https://github.com/ingres-si/ingressi/blob/develop/documentation/configuration.md) · Wiki: [[Environment Variables Reference]]
- [Security](https://github.com/ingres-si/ingressi/blob/develop/documentation/security.md) · Wiki: [[Security Configuration]]
- [Upgrade notes](https://github.com/ingres-si/ingressi/blob/develop/documentation/upgrade-notes.md)
- [Upgrading from Caddy Proxy Manager](https://github.com/ingres-si/ingressi/blob/develop/documentation/upgrading-to-ingressi.md)
- [PostgreSQL](https://github.com/ingres-si/ingressi/blob/develop/documentation/postgresql.md)
- [Setup checklist](https://github.com/ingres-si/ingressi/blob/develop/documentation/setup-checklist.md)
- [Instance sync](https://github.com/ingres-si/ingressi/blob/develop/documentation/instance-sync.md) · Wiki: [[Feature Guide Instance Sync]]
- [Fleet management](https://github.com/ingres-si/ingressi/blob/develop/ee/docs/fleet.md)
- [High availability](https://github.com/ingres-si/ingressi/blob/develop/ee/docs/high-availability.md)
- [Scheduled backups](https://github.com/ingres-si/ingressi/blob/develop/ee/docs/scheduled-backups.md)
- [Air-gapped installs](https://github.com/ingres-si/ingressi/blob/develop/ee/docs/air-gapped.md)

### Hosts and Certificates
- [Proxy hosts](https://github.com/ingres-si/ingressi/blob/develop/documentation/proxy-hosts.md) · [Proxy host editor](https://github.com/ingres-si/ingressi/blob/develop/documentation/proxy-host-editor.md) · Wiki: [[Feature Guide Proxy Hosts]]
- [L4 proxy hosts](https://github.com/ingres-si/ingressi/blob/develop/documentation/l4-proxy-hosts.md) · Wiki: [[Feature Guide L4 Proxy Hosts]]
- [Host tags](https://github.com/ingres-si/ingressi/blob/develop/documentation/host-tags.md)
- [Certificates](https://github.com/ingres-si/ingressi/blob/develop/documentation/certificates.md) · Wiki: [[Certificate Management]] · [[Feature Guide mTLS RBAC]]
- [Default response](https://github.com/ingres-si/ingressi/blob/develop/documentation/default-response.md)
- [Upstream DNS pinning](https://github.com/ingres-si/ingressi/blob/develop/documentation/upstream-dns-pinning.md)
- [Settings & Variables/Secrets](https://github.com/ingres-si/ingressi/blob/develop/documentation/settings.md)
- [API monetization](https://github.com/ingres-si/ingressi/blob/develop/ee/docs/api-monetization.md)

### Optional Protections
- [Web application firewall (Coraza + OWASP CRS 4.30)](https://github.com/ingres-si/ingressi/blob/develop/documentation/waf.md) · Wiki: [[Feature Guide WAF]]
- [Security events](https://github.com/ingres-si/ingressi/blob/develop/documentation/security-events.md)
- [Access lists and blocked sources](https://github.com/ingres-si/ingressi/blob/develop/documentation/access-lists.md) · Wiki: [[Feature Guide Access Lists]]
- [Geo blocking](https://github.com/ingres-si/ingressi/blob/develop/documentation/geo-blocking.md) · Wiki: [[Feature Guide Geo Blocking]]
- [Rate limiting](https://github.com/ingres-si/ingressi/blob/develop/documentation/rate-limiting.md)

### Users, Sign-in and Access
- [Forward auth portal](https://github.com/ingres-si/ingressi/blob/develop/documentation/forward-auth.md) · Wiki: [[Feature Guide Forward Auth]]
- [OAuth and OpenID Connect](https://github.com/ingres-si/ingressi/blob/develop/documentation/oauth.md)
- [Users and groups](https://github.com/ingres-si/ingressi/blob/develop/documentation/users-and-groups.md) · Wiki: [[Feature Guide User Management]]
- [Sign-in and directories](https://github.com/ingres-si/ingressi/blob/develop/documentation/sign-in-and-directories.md)
- [Multi-factor authentication and passkeys](https://github.com/ingres-si/ingressi/blob/develop/documentation/mfa.md)
- [Profile, sessions and API tokens](https://github.com/ingres-si/ingressi/blob/develop/documentation/profile.md) · Wiki: [[Feature Guide REST API]]
- [SAML single sign-on](https://github.com/ingres-si/ingressi/blob/develop/ee/docs/sso-saml.md) · [LDAP / Active Directory](https://github.com/ingres-si/ingressi/blob/develop/ee/docs/ldap.md) · [Enforced SSO](https://github.com/ingres-si/ingressi/blob/develop/ee/docs/sso-enforcement.md) · [SCIM provisioning](https://github.com/ingres-si/ingressi/blob/develop/ee/docs/scim.md)
- [Custom roles](https://github.com/ingres-si/ingressi/blob/develop/ee/docs/custom-roles.md) · [Access reviews](https://github.com/ingres-si/ingressi/blob/develop/ee/docs/access-reviews.md)

### Analytics, Alerts, Audit and Compliance
- [Overview](https://github.com/ingres-si/ingressi/blob/develop/documentation/overview.md) · [Needs attention](https://github.com/ingres-si/ingressi/blob/develop/documentation/needs-attention.md) · [Command palette](https://github.com/ingres-si/ingressi/blob/develop/documentation/command-palette.md)
- [Traffic analytics](https://github.com/ingres-si/ingressi/blob/develop/documentation/analytics.md) · [Charts](https://github.com/ingres-si/ingressi/blob/develop/documentation/charts.md) · Wiki: [[Feature Guide Analytics]]
- [AI analyst](https://github.com/ingres-si/ingressi/blob/develop/ee/docs/ai-analyst.md) · [Analytics questions](https://github.com/ingres-si/ingressi/blob/develop/ee/docs/analytics-questions.md)
- [Alerting](https://github.com/ingres-si/ingressi/blob/develop/ee/docs/alerting.md)
- [Audit log](https://github.com/ingres-si/ingressi/blob/develop/documentation/audit-log.md) · [Audit streaming](https://github.com/ingres-si/ingressi/blob/develop/ee/docs/audit-streaming.md) · Wiki: [[Feature Guide Audit Log]]
- [Configuration history](https://github.com/ingres-si/ingressi/blob/develop/ee/docs/config-history.md) · [Change approvals](https://github.com/ingres-si/ingressi/blob/develop/ee/docs/change-approvals.md)
- [Compliance reports](https://github.com/ingres-si/ingressi/blob/develop/ee/docs/compliance-reports.md) · [White-label](https://github.com/ingres-si/ingressi/blob/develop/ee/docs/white-label.md)

## External Links

- [Website](https://ingres.si/)
- [Main Repository](https://github.com/ingres-si/ingressi)
- [Releases](https://github.com/ingres-si/ingressi/releases)
- [Report Issues](https://github.com/ingres-si/ingressi/issues)
- [GitHub Discussions](https://github.com/ingres-si/ingressi/discussions)
- [Security Policy](https://github.com/ingres-si/ingressi/blob/develop/SECURITY.md)
- [Caddy Server Documentation](https://caddyserver.com/docs/)
