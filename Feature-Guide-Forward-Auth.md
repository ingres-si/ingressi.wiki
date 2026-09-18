# Feature Guide: Forward Auth Portal

Protect proxy hosts with CPM's built-in identity provider — no external IdP required.

## Table of Contents

1. [Overview](#overview)
2. [How It Works](#how-it-works)
3. [Enable Forward Auth on a Proxy Host](#enable-forward-auth-on-a-proxy-host)
4. [Excluded Paths](#excluded-paths)
5. [Groups](#groups)
6. [Per-Host Access Control](#per-host-access-control)
7. [Login Methods](#login-methods)
8. [Session Management](#session-management)
9. [Comparison with Authentik Integration](#comparison-with-authentik-integration)
10. [Troubleshooting](#troubleshooting)

---

## Overview

The Forward Auth Portal turns CPM into an identity provider for your proxy hosts. Instead of deploying a separate service like Authentik or Authelia, CPM handles authentication directly:

- Login portal with credential and OAuth support
- User groups with membership management
- Per-host access lists (users and/or groups)
- Session cookies scoped per protected host

---

## How It Works

1. A visitor requests a forward-auth-protected proxy host.
2. Caddy's `forward_auth` directive calls CPM's verify endpoint.
3. If the visitor has a valid session cookie, the request proceeds to the upstream.
4. If not, the visitor is redirected to CPM's login portal.
5. After successful login, CPM issues a session cookie and redirects back.
6. Subsequent requests include the cookie and pass verification automatically.

---

## Enable Forward Auth on a Proxy Host

1. Open **Proxy Hosts** and create or edit a host.
2. Scroll to the **Forward Auth** section and enable it.
3. Choose which **users** and/or **groups** may access the host.
4. Optionally configure **excluded paths** (see below).
5. Click **Save** / **Create**.

The host's Caddy config is regenerated with a `forward_auth` handler pointing to CPM's verify endpoint and a callback route for the login flow.

---

## Excluded Paths

Both CPM's built-in forward auth and Authentik forward auth let you define paths that bypass authentication while the rest of the host stays protected.

### How it works

- **Protected Paths mode** (whitelist): only the listed paths require authentication.
- **Excluded Paths mode** (blacklist): all paths require authentication except the listed ones.

If **Protected Paths** is set, it takes precedence and **Excluded Paths** is ignored.

### Configuration

1. Edit a proxy host with forward auth enabled.
2. Expand the **Protected Paths** or **Excluded Paths** field, whichever mode you want.
3. Enter comma-separated path patterns using Caddy's glob syntax, e.g. `/share/*, /rest/*, /public/*`.
4. Save.

Patterns are matched literally — a trailing `*` is required to match everything beneath a prefix. `/rest/` alone matches only that exact path, not `/rest/anything`.

Excluded-path routes are inserted before the catch-all auth route in the generated Caddy config so they are served without authentication.

**Example for Navidrome (music server):** set Excluded Paths to `/share/*, /rest/*` so Navidrome's sharing links and REST API (used by mobile clients) work without authentication, while the main web UI stays protected.

---

## Groups

Groups let you manage access at scale instead of per-user.

### Create a group

1. Open **Groups** in the sidebar.
2. Click **New Group**.
3. Enter a name (e.g. "Engineering", "External Contractors").
4. Add members from the user list.
5. Click **Create**.

### Assign a group to a proxy host

When editing a proxy host's forward auth settings, select the group in the access list. All current and future members of that group gain access automatically.

### Manage membership

Add or remove members from the group page at any time. Changes take effect on the next request (no restart needed).

---

## Per-Host Access Control

Each forward-auth-protected host maintains its own access list of allowed **users** and **groups**.

Key points:

- Access is **separate from the user's role** — even admins must be explicitly added.
- A user gains access if they are listed directly **or** belong to an allowed group.
- Removing a user from all allowed groups and the direct list revokes access immediately.

---

## Login Methods

The forward auth login portal supports:

- **Credentials** — username and password (same as dashboard login)
- **OAuth** — if OAuth is configured, users can sign in via the OAuth provider

Both methods create a forward auth session independent of the dashboard session.

---

## Session Management

- Forward auth sessions are stored server-side with a session cookie.
- Sessions are scoped to the protected host's domain.
- Sessions are revoked when a user's status changes away from "active".
- Rate limiting applies to the login portal (same settings as dashboard login).

---

## Comparison with Authentik Integration

| Feature | Forward Auth Portal | Authentik Integration |
|---------|--------------------|-----------------------|
| External service required | No | Yes (Authentik instance) |
| Login portal | Built into CPM | Authentik's portal |
| User management | CPM's user/group system | Authentik's user system |
| OAuth support | Via CPM's OAuth config | Native to Authentik |
| Header forwarding | Session user info | Authentik identity headers |
| Setup complexity | Low | Medium-High |

Use the built-in portal for simple setups. Use Authentik when you need its advanced features (SCIM, LDAP, multi-factor, etc.).

---

## Generic Forward Auth (Authelia etc.)

Besides the built-in portal and the Authentik integration, hosts can be protected by **any forward-auth server** — with first-class presets for Authelia. This also implements the **split browser vs API** pattern from issue #188 for mixed UI + API services (Klipper/Moonraker, Spoolman, ...).

### Enabling generic forward auth

1. Open **Proxy Hosts** and create or edit a host.
2. Expand **Generic Forward Auth** and enable it.
3. Pick a provider preset:
   - **Authelia** — prefills the endpoint `/api/authz/forward-auth` and the `Remote-*` copy headers.
   - **Custom** — any forward-auth server; you set the endpoint and copy headers yourself.
4. Set the **Auth Server URL** (e.g. `http://authelia:9091`) and the **Auth Endpoint**.
5. Save.

Global defaults for these fields can be set under **Settings → Forward Auth Defaults** and are synced to slave instances.

### Split browser vs API authentication

Mixed services need different behavior for humans and machines:

- **Browser requests** (an `Accept: text/html` header without `X-Requested-With`) go through the normal forward-auth flow: the auth server's redirect to its login portal passes through untouched.
- **Everything else** — API clients and WebSocket handshakes — can get a **plain 401** instead of a login page. Enable **"Return 401 for non-browser clients"** and CPM generates two routes: the browser route keeps the redirect flow, while the API route converts any 3xx from the auth server into `401 Unauthorized`. This matters for clients that cannot follow a login redirect mid-handshake (slicers, WebSocket consumers, mobile apps).

For Authelia's `/api/authz/forward-auth` endpoint the auth server performs this negotiation itself (302 for browsers, 401 for API clients) — the split still helps when the endpoint always redirects, and it guarantees WebSocket handshakes never receive an HTML login page.

To point Authelia at the right portal for redirects, append the portal URL to the endpoint, e.g. `/api/authz/forward-auth?authelia_url=https://auth.example.com`.

### Bypass headers (upstream-managed API keys)

Some services authenticate machine clients themselves (e.g. Moonraker's `X-Api-Key`). Add such header names under **Bypass Headers** — requests carrying any of them skip forward auth entirely and go straight to the upstream, which enforces its own key check. This is the maintainable, UI-driven replacement for hand-writing `customPreHandlersJson` subroutes.

Spoofing protection: every header CPM copies from the auth response (e.g. `Remote-User`) is automatically **stripped from incoming requests** on all of the host's routes, so a client cannot forge an identity to the upstream.

### Protected / excluded paths

Same semantics as the other forward-auth modes:

- **Protected Paths** — only the listed paths require authentication.
- **Excluded Paths** — all paths require authentication except the listed ones.

### Comparison of the three forward-auth modes

| | Forward Auth Portal (CPM) | Authentik Integration | Generic Forward Auth |
|---|---|---|---|
| Auth service | CPM itself | Authentik outpost | Authelia / any forward-auth server |
| User directory | CPM users & groups | Authentik | Authelia (or the external IdP) |
| Browser login | CPM portal | Authentik portal | Auth server's portal redirect |
| API clients | 302 to portal | JSON 401 | 401 via split mode (or auth-server negotiation) |
| Upstream-managed API keys | Excluded paths only | Excluded paths only | First-class **bypass headers** |

---

## Troubleshooting

### Redirect loop after login

- Verify the proxy host's domain resolves to Caddy.
- Check that the forward auth callback route is reachable.
- Ensure `BASE_URL` is set correctly in `.env`.

### User cannot access a protected host

- Confirm the user is in the host's forward auth access list (directly or via group).
- Check the user's status is "active" on the Users page.

### OAuth login not available on portal

- Ensure `OAUTH_ENABLED=true` and OAuth credentials are configured in `.env`.

### Generic forward auth returns 401 for browser users

- Check that the browser actually sends `Accept: text/html` (normal navigation does).
- A request with `X-Requested-With` set is treated as an API call — this is intentional.
- If the API/WebSocket split is not needed, disable "Return 401 for non-browser clients" so one unified route serves everyone.

### Generic forward auth redirects machine clients to the login portal

- Enable "Return 401 for non-browser clients" (API split), or use an auth endpoint that negotiates browser vs API itself (Authelia's `/api/authz/forward-auth`).
- For clients the upstream authenticates itself, add the header to **Bypass Headers** (e.g. `X-Api-Key`).

---

## Related Documentation

- [[Feature Guide Proxy Hosts]] - Proxy host configuration
- [[OAuth Authentication Setup]] - Configure OAuth providers
- [[Feature Guide Access Lists]] - HTTP Basic Auth (alternative to forward auth)
- [[Security Configuration]] - Production security hardening

---

**Need help?** [Open an issue](https://github.com/fuomag9/caddy-proxy-manager/issues) with your host configuration and relevant logs.
