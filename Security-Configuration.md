# Security Configuration

> **Canonical references:**
> - **[documentation/security.md](https://github.com/ingres-si/ingressi/blob/develop/documentation/security.md)** — production checklist, built-in protections, rotating `SESSION_SECRET`
> - **[SECURITY.md](https://github.com/ingres-si/ingressi/blob/develop/SECURITY.md)** — vulnerability disclosure policy and signed image verification
> - **[documentation/mfa.md](https://github.com/ingres-si/ingressi/blob/develop/documentation/mfa.md)** — TOTP authenticator apps, backup codes, passkeys, and enforcement policy

## Key Security Features

- **Fail-closed startup:** Production installs refuse to start with empty, short, or example `SESSION_SECRET` / `ADMIN_PASSWORD` values.
- **Secrets encrypted at rest:** DNS provider credentials, OAuth client secrets, Variables & Secrets (`/settings/variables`), certificate/CA private keys, and sync tokens are encrypted with AES-256-GCM.
- **Signed supply chain:** Release images on `ghcr.io/ingres-si/ingressi-*` are signed with Sigstore cosign keyless signing, with SBOMs and provenance attestations.
- **MFA & passkeys:** Authenticator apps, backup codes, and passkeys with an optional policy requiring MFA for admins or all users.
- **Tamper-evident audit log:** Every change and sign-in is linked into a verifiable hash chain, with optional SIEM streaming ([ee/docs/audit-streaming.md](https://github.com/ingres-si/ingressi/blob/develop/ee/docs/audit-streaming.md)).
- **Sealed instance sync:** Secrets are sealed to each replica's pinned sync key (`documentation/instance-sync.md`).
- **Safe Caddy reloads:** Changes Caddy rejects are rolled back instead of leaving a broken configuration behind.

## Reporting a Vulnerability

Report privately via [GitHub private vulnerability reporting](https://github.com/ingres-si/ingressi/security/advisories/new) or `security@ingres.si` — never in a public issue.

## Related Documentation

- [[Rootless Docker Operation]] · [[Installation Guide]] · [[Feature Guide WAF]]
