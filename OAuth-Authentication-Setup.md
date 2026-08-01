# OAuth Authentication Setup

Add SSO to Caddy Proxy Manager with Authentik, Keycloak, Auth0, or any OIDC provider.

## Table of Contents

1. [What OAuth Does](#what-oauth-does)
2. [Supported Providers](#supported-providers)
3. [Environment Variables](#environment-variables)
4. [Provider Setup Guides](#provider-setup-guides)
5. [Redirect URI Configuration](#redirect-uri-configuration)
6. [Account Linking](#account-linking)
7. [Troubleshooting](#troubleshooting)

---

## What OAuth Does

Adds a "Sign in with {Provider}" button to the login page. Users can either use their regular password or OAuth. Works with any OIDC-compliant provider.

The flow:
1. Click "Sign in with {Provider}"
2. Authenticate with your provider
3. Get redirected back and logged in
4. Optionally link OAuth to existing password accounts

OIDC auto-discovery means you usually just need to set the issuer URL and it figures out the rest.

### Configuring via UI (Recommended)

As of 1.0-RC, OAuth providers can be added and managed from **Settings → OAuth Providers** in the admin dashboard. This is the recommended approach:

1. Navigate to **Settings → OAuth Providers** and click **Add Provider**
2. Fill in the provider name, client ID, client secret, and issuer URL
3. The **Callback URL** is displayed for each provider — copy it and add it to your OAuth provider's allowed redirect URIs

Environment-configured providers (`OAUTH_*` env vars) appear as read-only "ENV" entries and can be enabled/disabled from the UI but not edited.

---

## Supported Providers

Any OIDC-compliant provider is supported, including:

- **Authentik** - Open source identity provider
- **Keycloak** - Open source identity and access management
- **Auth0** - Commercial identity platform
- **Okta** - Enterprise identity provider
- **Azure AD** - Microsoft identity platform
- **Google** - Google OAuth (with OIDC)
- **Generic OIDC** - Any OpenID Connect provider

### Provider Requirements

- OpenID Connect (OIDC) discovery support preferred
- OAuth 2.0 authorization code flow
- Ability to configure redirect URIs
- Client ID and Client Secret

---

## Environment Variables

Configure OAuth via environment variables in `.env`:

### Required Variables

```bash
# Enable OAuth
OAUTH_ENABLED=true

# Provider information
OAUTH_PROVIDER_NAME="Authentik"  # Display name on login page
OAUTH_CLIENT_ID="your-client-id"
OAUTH_CLIENT_SECRET="your-client-secret"
OAUTH_ISSUER="https://auth.example.com/application/o/app/"
```

### Optional Variables

```bash
# Manual endpoint override (if auto-discovery fails)
OAUTH_AUTHORIZATION_URL="https://..."
OAUTH_TOKEN_URL="https://..."
OAUTH_USERINFO_URL="https://..."

# Account creation and linking
AUTH_ALLOW_OAUTH_REGISTRATION=false  # Allow first-time OAuth/OIDC users to create accounts
OAUTH_ALLOW_AUTO_LINKING=false        # Auto-link identities to existing accounts
```

### Complete Example

```bash
# .env file
BASE_URL="https://proxy.example.com"

# OAuth configuration
OAUTH_ENABLED=true
OAUTH_PROVIDER_NAME="Authentik"
OAUTH_CLIENT_ID="caddy-proxy-manager"
OAUTH_CLIENT_SECRET="your-secret-here"
OAUTH_ISSUER="https://auth.example.com/application/o/caddy-proxy/"

# Optional: auto-linking
OAUTH_ALLOW_AUTO_LINKING=false
```

See [[Environment Variables Reference]] for detailed documentation.

---

## Provider Setup Guides

### Authentik

**Step 1: Create Provider in Authentik**

1. Navigate to Applications → Providers
2. Click "Create" → Select "OAuth2/OpenID Provider"
3. Configure provider:
   - Name: `Caddy Proxy Manager`
   - Authorization flow: `default-provider-authorization-implicit-consent`
   - Client type: `Confidential`
   - Redirect URIs: `{BASE_URL}/api/auth/oauth2/callback/{provider-id}`
     - Example: `https://proxy.example.com/api/auth/callback/oauth2`

4. Click "Create"
5. Note the `Client ID` and `Client Secret`

**Step 2: Create Application**

1. Navigate to Applications → Applications
2. Click "Create"
3. Configure:
   - Name: `Caddy Proxy Manager`
   - Slug: `caddy-proxy`
   - Provider: Select the provider created above

4. Save

**Step 3: Get Issuer URL**

Navigate to your provider and find the "OpenID Configuration URL":
```
https://auth.example.com/application/o/caddy-proxy/
```

**Step 4: Configure Environment**

```bash
# .env
OAUTH_ENABLED=true
OAUTH_PROVIDER_NAME="Authentik"
OAUTH_CLIENT_ID="your-client-id"
OAUTH_CLIENT_SECRET="your-client-secret"
OAUTH_ISSUER="https://auth.example.com/application/o/caddy-proxy/"
```

**Step 5: Restart**

```bash
docker compose restart web
```

---

### Keycloak

**Step 1: Create Client**

1. Navigate to Clients → Create
2. Configure:
   - Client ID: `caddy-proxy-manager`
   - Client Protocol: `openid-connect`
   - Root URL: `{BASE_URL}`

3. Click "Save"

**Step 2: Configure Client**

1. Access Type: `confidential`
2. Valid Redirect URIs:
   ```
   {BASE_URL}/api/auth/oauth2/callback/{provider-id}
   ```
3. Save

**Step 3: Get Client Secret**

1. Navigate to "Credentials" tab
2. Copy the "Secret"

**Step 4: Get Issuer URL**

Format: `https://{keycloak-host}/realms/{realm-name}`

Example: `https://keycloak.example.com/realms/master`

**Step 5: Configure Environment**

```bash
# .env
OAUTH_ENABLED=true
OAUTH_PROVIDER_NAME="Keycloak"
OAUTH_CLIENT_ID="caddy-proxy-manager"
OAUTH_CLIENT_SECRET="your-client-secret"
OAUTH_ISSUER="https://keycloak.example.com/realms/master"
```

---

### Auth0

**Step 1: Create Application**

1. Navigate to Applications → Applications
2. Click "Create Application"
3. Choose "Regular Web Application"
4. Name: `Caddy Proxy Manager`

**Step 2: Configure Application**

1. Allowed Callback URLs:
   ```
   {BASE_URL}/api/auth/oauth2/callback/{provider-id}
   ```

2. Save

**Step 3: Get Credentials**

1. Note the "Client ID"
2. Note the "Client Secret"
3. Note the "Domain" (e.g., `yourtenant.auth0.com`)

**Step 4: Configure Environment**

```bash
# .env
OAUTH_ENABLED=true
OAUTH_PROVIDER_NAME="Auth0"
OAUTH_CLIENT_ID="your-client-id"
OAUTH_CLIENT_SECRET="your-client-secret"
OAUTH_ISSUER="https://yourtenant.auth0.com/"
```

---

### Generic OIDC Provider

For any OIDC-compliant provider:

**Step 1: Create OAuth Client**

1. Create OAuth2/OIDC client in your provider
2. Set redirect URI: `{BASE_URL}/api/auth/oauth2/callback/{provider-id}`
3. Get client ID and secret

**Step 2: Find OIDC Discovery URL**

Usually: `https://your-provider.com/.well-known/openid-configuration`

The issuer is the base URL before `/.well-known/...`

**Step 3: Configure Environment**

```bash
# .env
OAUTH_ENABLED=true
OAUTH_PROVIDER_NAME="My Provider"
OAUTH_CLIENT_ID="your-client-id"
OAUTH_CLIENT_SECRET="your-client-secret"
OAUTH_ISSUER="https://your-provider.com/"
```

---

## Redirect URI Configuration

### What is the Redirect URI?

The redirect URI is where the OAuth provider sends users after authentication.

### Format

```
{BASE_URL}/api/auth/oauth2/callback/{provider-id}
```

The `{provider-id}` is unique per provider:
- **UI-created providers:** a random UUID (e.g. `a1b2c3d4-...`)
- **Environment-configured providers:** derived from `OAUTH_PROVIDER_NAME` (lowercased slug with hash suffix, e.g. `authentik-QXV0aG`)

The exact callback URL for each provider is displayed in **Settings → OAuth Providers**.

### Examples

```
https://proxy.example.com/api/auth/oauth2/callback/a1b2c3d4-e5f6-7890-abcd-ef1234567890
https://proxy.example.com/api/auth/oauth2/callback/authentik-QXV0aG
```

> **Upgrading from < 1.0-RC:** The old callback URL format (`/api/auth/callback/oauth2`) no longer works. You must update the redirect URI in your OAuth provider to the new format.

### Important Notes

1. **Must match BASE_URL exactly**
   - Include http:// or https://
   - Match port if not 80/443
   - No trailing slash on base URL

2. **Configure in OAuth provider**
   - Add to allowed redirect URIs
   - Some providers allow wildcards, others don't
   - Multiple redirect URIs may be supported

3. **HTTPS recommended**
   - Use HTTPS in production
   - Some providers require HTTPS
   - Local development may use HTTP

---

## Account Linking

### Manual Linking (Default)

Users can link OAuth to existing accounts from the profile page:

1. Log in with username/password
2. Navigate to Profile
3. Click "Link OAuth Account"
4. Authenticate with OAuth provider
5. Accounts are linked

**Benefits:**
- User controls linking
- More secure
- Prevents accidental linking

### Automatic Linking

Enable with `OAUTH_ALLOW_AUTO_LINKING=true`

**How it works:**
- User logs in with OAuth
- If account exists without password, automatically links
- If account has password, requires manual linking

**Use cases:**
- Migrating from password to OAuth
- Pre-created accounts without passwords
- Simplified onboarding

**Security consideration:**
- Less secure than manual linking
- User doesn't confirm the link
- Only recommended for trusted environments

### Unlinking Accounts

Users can unlink their OAuth account from the **Profile** page, provided they have a password set first. This removes all OAuth account links and reverts to credentials-only login.

---

## Troubleshooting

### Redirect URI Mismatch

**Error:** `redirect_uri_mismatch`

**Cause:** BASE_URL doesn't match configured redirect URI

**Solution:**
1. Check `BASE_URL` in `.env`:
   ```bash
   BASE_URL="https://proxy.example.com"  # No trailing slash
   ```

2. Verify redirect URI in OAuth provider (check **Settings → OAuth Providers** for exact URL):
   ```
   {BASE_URL}/api/auth/oauth2/callback/{provider-id}
   ```

3. Restart containers:
   ```bash
   docker compose restart web
   ```

---

### OIDC Discovery Failed

**Error:** `Failed to discover OIDC endpoints`

**Cause:** OIDC discovery endpoint not accessible or malformed

**Solution:**

1. Test discovery endpoint manually:
   ```bash
   curl https://auth.example.com/application/o/app/.well-known/openid-configuration
   ```

2. If discovery fails, use manual endpoints:
   ```bash
   OAUTH_AUTHORIZATION_URL="https://..."
   OAUTH_TOKEN_URL="https://..."
   OAUTH_USERINFO_URL="https://..."
   ```

3. Check issuer URL format (trailing slash may be required)

---

### OAuth Login Button Not Showing

**Cause:** OAuth not properly enabled

**Solution:**

1. Verify `OAUTH_ENABLED=true` in `.env`
2. Check all required variables are set:
   - OAUTH_CLIENT_ID
   - OAUTH_CLIENT_SECRET
   - OAUTH_ISSUER
3. Check logs:
   ```bash
   docker compose logs web | grep -i oauth
   ```

4. Restart containers after changes

---

### Invalid Client Error

**Error:** `invalid_client` or `unauthorized_client`

**Cause:** Client ID/secret mismatch or client not authorized

**Solution:**

1. Verify client ID and secret are correct
2. Check client is enabled in OAuth provider
3. Verify redirect URI is configured
4. Check client type is "confidential" not "public"

---

### User Info Fetch Failed

**Error:** Failed to get user information

**Cause:** Userinfo endpoint not accessible or token invalid

**Solution:**

1. Check OAUTH_USERINFO_URL if manually set
2. Verify token scopes include `profile` and `email`
3. Check OAuth provider logs
4. Test userinfo endpoint manually with access token

---

### Account Linking Not Working

**Symptom:** Can't link OAuth to existing account

**Cause:** Account already has password or auto-linking disabled

**Solution:**

1. Enable auto-linking:
   ```bash
   OAUTH_ALLOW_AUTO_LINKING=true
   ```

2. Or use manual linking from profile page

3. Ensure account doesn't already have password set

---

## OAuth and Forward Auth

OAuth login is also available on the forward auth login portal. When a user accesses a forward-auth-protected proxy host and is redirected to the CPM login portal, they can sign in with OAuth instead of credentials.

This means OAuth users can access forward-auth-protected apps without needing a separate password — as long as they are in the host's access list (directly or via a group).

See [[Feature Guide Forward Auth]] for details.

---

## Related Documentation

- [[Environment Variables Reference]] - OAuth variable documentation
- [[Security Configuration]] - OAuth security considerations
- [[Feature Guide Forward Auth]] - Forward auth portal (uses OAuth login)
- [[Feature Guide User Management]] - User roles and OAuth user management
- [[Installation Guide]] - Initial setup
- [[Troubleshooting]] - General troubleshooting

---

**Need help?** [Open an issue](https://github.com/fuomag9/caddy-proxy-manager/issues) with your OAuth provider details.
