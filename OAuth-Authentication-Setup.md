# OAuth Authentication Setup

Configure OpenID Connect (OIDC) / OAuth2 dashboard single sign-on for **Ingressi** with Authentik, Keycloak, Auth0, Okta, Microsoft Entra ID, Google, or any OIDC provider.

> **Canonical references:** [OAuth and OpenID Connect sign-in](https://github.com/ingres-si/ingressi/blob/develop/documentation/oauth.md) · [Sign-in and directories](https://github.com/ingres-si/ingressi/blob/develop/documentation/sign-in-and-directories.md) · [SAML SSO](https://github.com/ingres-si/ingressi/blob/develop/ee/docs/sso-saml.md) · [LDAP / Active Directory](https://github.com/ingres-si/ingressi/blob/develop/ee/docs/ldap.md) · [Enforced SSO](https://github.com/ingres-si/ingressi/blob/develop/ee/docs/sso-enforcement.md) · [SCIM provisioning](https://github.com/ingres-si/ingressi/blob/develop/ee/docs/scim.md)

## Prerequisites

Set `BASE_URL` in `.env` to the exact public HTTPS URL users open for the dashboard, then recreate the web container:

```env
BASE_URL=https://dash.example.com
```

```bash
docker compose up -d --force-recreate web
```

`BASE_URL` is used for OAuth redirect URIs, trusted origins, WebAuthn/passkeys, and forward-auth redirects.

## Option A: Configure in the Dashboard (Recommended)

1. Open **Sign-in and directories → OAuth providers** (`/oauth-providers`).
2. Click **Add provider**.
3. Enter the **Name**, **Client ID**, **Client Secret**, and **Issuer URL** (OIDC discovery automatically populates the endpoints).
4. Copy the displayed **Callback URL** and register it as an allowed redirect URI in your identity provider.
5. Save and enable the provider.

Client secrets are encrypted at rest with AES-256-GCM.

## Option B: Configure via Environment Variables

```env
OAUTH_ENABLED=true
OAUTH_PROVIDER_NAME=Authentik
OAUTH_CLIENT_ID=your-client-id
OAUTH_CLIENT_SECRET=your-client-secret
OAUTH_ISSUER=https://auth.example.com/application/o/ingressi/
# Optional overrides when discovery is unavailable:
# OAUTH_AUTHORIZATION_URL=
# OAUTH_TOKEN_URL=
# OAUTH_USERINFO_URL=
# Optional account behaviour:
# OAUTH_ALLOW_AUTO_LINKING=false
# AUTH_ALLOW_OAUTH_REGISTRATION=false
# AUTH_ALLOW_OAUTH_ROLE_FROM_CLAIMS=false
```

Environment-configured providers appear read-only in the UI and can be toggled on/off without editing `.env`.

## Callback URL Format

Better Auth handles OAuth callbacks at:

```
https://dash.example.com/api/auth/oauth2/callback/<provider-id>
```

Always copy the exact URL shown on the **OAuth providers** page rather than guessing `<provider-id>`.

## Provider Setup Quick Notes

### Authentik
1. Create an **OAuth2/OpenID Provider** (Confidential client) and attach an Application.
2. Add the Ingressi Callback URL to **Redirect URIs**.
3. Use `https://auth.example.com/application/o/<app-slug>/` (including trailing slash) as the **Issuer URL**.
4. Ensure scopes include `openid profile email`.

### Keycloak
1. Create a Client in your realm with **Client authentication** enabled and **Standard flow** enabled.
2. Add the Callback URL under **Valid redirect URIs**.
3. Issuer URL: `https://keycloak.example.com/realms/<realm>`.

### Auth0 / Okta
1. Create a Regular Web Application / OIDC Web App.
2. Add the Callback URL to **Allowed Callback URLs** / **Sign-in redirect URIs**.
3. Use your tenant issuer URL (e.g. `https://<tenant>.auth0.com/` or `https://<domain>.okta.com/oauth2/default`).

### Microsoft Entra ID (Azure AD)
1. Register an app in **App registrations** with Web redirect URI set to the Ingressi Callback URL.
2. Create a client secret under **Certificates & secrets**.
3. Issuer URL: `https://login.microsoftonline.com/<tenant-id>/v2.0`.

### Google
1. Create an **OAuth client ID** (Web application) in Google Cloud Console.
2. Add the Callback URL to **Authorized redirect URIs**.
3. Issuer URL: `https://accounts.google.com`.

## Account Creation and Linking

- **Self-registration via OAuth:** Controlled by `AUTH_ALLOW_OAUTH_REGISTRATION` (default `false`). When `false`, first-time OAuth identities cannot create accounts.
- **Role from claims:** `AUTH_ALLOW_OAUTH_ROLE_FROM_CLAIMS` (default `false`). When `false`, new OAuth users start as `user` / `active`.
- **Auto-linking:** `OAUTH_ALLOW_AUTO_LINKING` (default `false`). Users can manually link or unlink OAuth from **Profile**. Unlinking requires a working username/password sign-in.
- **Adding a password to an OAuth-only account:** Requires a sign-in within the last 10 minutes.
- **Reusing sessions for proxied apps:** Users signed in to the dashboard through OIDC, SAML, or LDAP are automatically signed in to any proxy host protected by the built-in forward-auth portal that they are granted access to.

## Other Sign-In Methods

- **SAML 2.0:** [ee/docs/sso-saml.md](https://github.com/ingres-si/ingressi/blob/develop/ee/docs/sso-saml.md)
- **LDAP / Active Directory:** [ee/docs/ldap.md](https://github.com/ingres-si/ingressi/blob/develop/ee/docs/ldap.md)
- **Enforced SSO (disable password login except break-glass accounts):** [ee/docs/sso-enforcement.md](https://github.com/ingres-si/ingressi/blob/develop/ee/docs/sso-enforcement.md)
- **SCIM 2.0 user/group provisioning:** [ee/docs/scim.md](https://github.com/ingres-si/ingressi/blob/develop/ee/docs/scim.md)

## Troubleshooting

- **Redirect URI mismatch:** Verify `BASE_URL` matches the exact scheme/host/port in your browser and recreate `web`.
- **Disabled users:** Disabled accounts are denied Better Auth sessions and existing sessions are revoked.
- **OAuth email rejected:** Emails without `@` or ending in `@localhost` are rejected during OAuth sign-up.

## Related Documentation

- [OAuth (canonical docs)](https://github.com/ingres-si/ingressi/blob/develop/documentation/oauth.md)
- [MFA and passkeys](https://github.com/ingres-si/ingressi/blob/develop/documentation/mfa.md)
- [[Troubleshooting]]
