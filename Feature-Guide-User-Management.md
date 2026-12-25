# Feature Guide: User Management

> **Canonical references:**
> - **[documentation/users-and-groups.md](https://github.com/ingres-si/ingressi/blob/develop/documentation/users-and-groups.md)** — accounts, groups, built-in roles, deleting users
> - **[documentation/mfa.md](https://github.com/ingres-si/ingressi/blob/develop/documentation/mfa.md)** — TOTP authenticator apps, passkeys, and MFA policy
> - **[documentation/sign-in-and-directories.md](https://github.com/ingres-si/ingressi/blob/develop/documentation/sign-in-and-directories.md)** — sign-in overview
> - **[ee/docs/custom-roles.md](https://github.com/ingres-si/ingressi/blob/develop/ee/docs/custom-roles.md)** — fine-grained custom roles and tag scoping

## Key Capabilities

- **Built-in roles:** `admin`, `user`, and `viewer`, plus **custom roles** scoped to tagged hosts.
- **Groups:** Manage access to hosts behind the built-in forward-auth portal.
- **Enterprise directories:** OpenID Connect (OIDC), SAML 2.0, LDAP / Active Directory, enforced SSO with break-glass accounts, and SCIM 2.0 provisioning.
- **Password & username policy:** 12–256 chars (upper, lower, digit, symbol) across all creation/reset paths; dashboard login uses sign-in username while the forward-auth portal accepts username or email.
- **Clean deletions:** Deleting a user revokes sessions, API tokens, MFA/passkeys, OAuth links, and group memberships while preserving audit history.

## Related Documentation

- [[OAuth Authentication Setup]] · [[Feature Guide Forward Auth]]
- [Users and groups (canonical docs)](https://github.com/ingres-si/ingressi/blob/develop/documentation/users-and-groups.md)
