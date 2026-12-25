# Feature Guide: REST API

> **Canonical references:**
> - **Interactive OpenAPI 3.1 docs:** Visit `/api-docs` on your Ingressi instance (spec at `/api/v1/openapi.json`).
> - **[documentation/profile.md](https://github.com/ingres-si/ingressi/blob/develop/documentation/profile.md)** — creating and scoping Bearer API tokens
> - **[ee/docs/custom-roles.md](https://github.com/ingres-si/ingressi/blob/develop/ee/docs/custom-roles.md)** — complete permission catalogue and tag scoping

## Key Endpoints Overview

All REST endpoints live under `/api/v1/` and authenticate with `Authorization: Bearer <token>` (or session cookie):

- **Hosts & routing:** `/api/v1/proxy-hosts` (plus `/preview`), `/api/v1/l4-proxy-hosts`, `/api/v1/variables`
- **Certificates & DNS:** `/api/v1/certificates`, `/api/v1/certificates/overview`, `/api/v1/certificates/managed`, `/api/v1/dns-providers`
- **Protections:** `/api/v1/waf/*`, `/api/v1/access-lists/*`, `/api/v1/settings/waf`, `/api/v1/settings/geoblock`, `/api/v1/settings/rate-limit`
- **Settings & sync:** `/api/v1/settings/*` (including `trusted-proxies`, `response-headers`, `acme`, `general`), `/api/v1/instances/*`
- **Observe & audit:** `/api/v1/analytics/*`, `/api/v1/alert-*`, `/api/v1/audit-log/*`, `/api/v1/overview/attention`
- **Identity & compliance:** `/api/v1/users`, `/api/v1/groups`, `/api/v1/roles`, `/api/v1/mfa/policy`, `/api/v1/access-reviews`, `/api/v1/compliance/*`

## Notes

- `config:import` and `backups:restore` are administrator-level permissions.
- Changing a proxy host's access list requires `access_lists:write`.
- The `license:read` and `license:write` permissions were removed in v2.1.0 (every feature is free).

## Related Documentation

- [Profile & API tokens (canonical docs)](https://github.com/ingres-si/ingressi/blob/develop/documentation/profile.md)
- [Custom roles & permissions (canonical docs)](https://github.com/ingres-si/ingressi/blob/develop/ee/docs/custom-roles.md)
