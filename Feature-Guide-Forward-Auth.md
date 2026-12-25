# Feature Guide: Forward Auth

> **Canonical reference:** This page is a summary. Full documentation lives in [documentation/forward-auth.md](https://github.com/ingres-si/ingressi/blob/develop/documentation/forward-auth.md).

## Key Capabilities

- **Built-in sign-in portal** per host (plus support for external Authentik, Authelia, or generic forward-auth servers).
- **Dashboard SSO reuse:** Users signed in to the Ingressi dashboard through OIDC, SAML, or LDAP are signed in automatically to apps they are granted access to.
- **Sign in with username or email:** The portal accepts sign-in usernames, email addresses, or portal names (`<name>@localhost`).
- **Identity headers:** Sends `X-Ingressi-User`, `X-Ingressi-Email`, `X-Ingressi-Groups`, and `X-Ingressi-User-Id` (deprecated `X-CPM-*` headers remain temporarily for migration). Session cookie: `_ingressi_fa` (legacy `_cpm_fa` still accepted).
- **Skip sign-in from:** Allow listed IPs, CIDR ranges, or `private_ranges` to bypass sign-in while still enforcing WAF, access lists, and rate limits.
- **Split browser vs API auth & excluded paths:** Configure paths that require sign-in, paths that bypass it, and API bypass rules.
- **WebSockets & non-standard ports:** WebSockets work seamlessly on sign-in protected hosts; set `FORWARD_AUTH_ALLOWED_PORTS` if serving sites on non-443 ports.

## Related Documentation

- [Forward auth portal (canonical docs)](https://github.com/ingres-si/ingressi/blob/develop/documentation/forward-auth.md)
- [[OAuth Authentication Setup]] · [[Feature Guide User Management]] · [[Troubleshooting]]
