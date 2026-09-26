# Feature Guide: User Management & Roles

Manage user accounts, roles, and access from the admin dashboard.

## Table of Contents

1. [User Roles](#user-roles)
2. [Users Page](#users-page)
3. [Managing Users](#managing-users)
4. [Passwords](#passwords)
5. [Sign-in Usernames](#sign-in-usernames)
6. [Groups](#groups)
7. [Default Accounts](#default-accounts)
8. [OAuth Users](#oauth-users)
9. [API Access](#api-access)

---

## User Roles

CPM has three roles with increasing privileges:

| Capability | Viewer | User | Admin |
|------------|:------:|:----:|:-----:|
| Log in to the dashboard | Yes | Yes | Yes |
| View own profile | Yes | Yes | Yes |
| Access forward-auth-protected apps (when granted) | Yes | Yes | Yes |
| Manage proxy hosts, certificates, access lists | No | No | Yes |
| Manage users, groups, and settings | No | No | Yes |
| View analytics, audit log, and API docs | No | No | Yes |
| Create and manage own API tokens | Yes | Yes | Yes |
| Access role-appropriate REST API endpoints (`/api/v1/`) | Yes | Yes | Yes |

### Role descriptions

- **Viewer** — Can log in and access forward-auth-protected apps they've been granted. Cannot see or change any configuration.
- **User** — Same as Viewer. Intended for users who only need forward auth access.
- **Admin** — Full access to all features, settings, and the REST API.

New users (including OAuth sign-ups) default to the **user** role.

API tokens can only be created from an authenticated dashboard session; an existing bearer token cannot mint replacement credentials. Viewer and user tokens are limited to the same user-scoped API capabilities as their owner. See [[Feature Guide REST API]].

---

## Users Page

The Users page is available to admins at **Users** in the sidebar.

Features:
- **Search** — Filter users by name, email, or role
- **User count** — Shows total matching users
- **Inline editing** — Edit role, status, display name, and email without leaving the page
- **Status management** — Disable or re-enable accounts
- **Deletion** — Permanently remove user accounts
- **Sign-in usernames** — A user's sign-in username is shown next to their email when the two differ (since the release after v1.12.0; see [Sign-in Usernames](#sign-in-usernames))

Errors such as a rejected password or a duplicate email (*"A user with this email already exists"*) are shown on the page, and the form keeps what was entered (since the release after v1.12.0).

---

## Managing Users

### Create a user

Admins can create new users directly from the Users page:

1. Click **Create User** (top right of the Users page).
2. Fill in the form: email, display name, role, and password. The password must meet the [password policy](#password-policy).
3. Click **Create**.

The new user can immediately log in at `/login` with the sign-in username made from their email (see [Sign-in Usernames](#sign-in-usernames)) and the provided password.

### Edit a user

1. Click the **edit** icon on a user row.
2. Change the role, display name, or email.
3. Click **Save**.

### Disable a user

1. Click the **disable** icon on a user row.
2. The user's status changes to "disabled".
3. Disabled users cannot log in or access forward-auth-protected hosts.
4. To re-enable, click the **enable** icon.

### Delete a user

1. Click the **delete** icon on a user row.
2. Confirm the deletion.
3. The user is permanently removed.

*(since the release after v1.12.0)* Deleting a user (**Users** page or `DELETE /api/v1/users/:id`) also deletes their sessions, the API tokens they created, their sign-in methods (password and OAuth accounts) and pending OAuth links, their forward-auth sessions and access grants, and their group memberships. Proxy hosts, L4 hosts, certificates, CAs, client certificates, access lists, mTLS roles and rules, and groups they owned or created are kept without an owner, and their audit log entries are kept without a user.

Older releases deleted only the user row. On startup, CPM removes the rows those deletions left behind, logged as `Cleared rows left by deleted user id(s) <ids>`, so a new account that gets a deleted user's id (the primary admin is always id 1) does not inherit their API tokens, sessions or OAuth links. Nothing needs to be done.

### Safety guards

- You cannot change your own role or status (prevents accidental lockout).
- You cannot delete your own account.

---

## Passwords

*(since the release after v1.12.0)*

### Password policy

Every way of setting a password uses the same rules as `ADMIN_PASSWORD` (at least 12 characters, upper- and lowercase letters, a digit, and a special character), and additionally allows at most 256 characters. It applies to:

- **Create User** on the Users page, and `POST /api/v1/users`
- **Change Password** and **Set Password** on the Profile page
- Better Auth self-registration (`AUTH_ALLOW_SELF_REGISTRATION=true`); Better Auth's `/api/auth/reset-password` is checked too, although CPM has no way to issue reset tokens

A rejected password is answered with the requirements it misses, e.g. `Password must be at least 12 characters long, must include at least one number` (the Profile page's server check says `New password must …`).

### Changing a password

Changing or setting a password on the Profile page signs out the user's other dashboard sessions and all of their forward-auth sessions. The current session stays signed in.

API tokens are separate credentials and keep working. The confirmation says so: *"Password updated. Your other sessions have been signed out. API tokens are not affected; revoke them under API Tokens if needed."* Revoke them under **Profile → API Tokens** if they may be compromised.

### First password for an OAuth-only account

An account without a password has no current password to prove, so **Set Password** only works within 10 minutes of signing in. After that it fails with *"Please sign in again before setting a password."* Sign out, sign in again with OAuth, and set the password right away.

The user can then sign in at `/login` with the **Sign-in username** shown on their Profile page (see below).

The Profile page only receives whether the account has a password, never the password hash.

---

## Sign-in Usernames

*(since the release after v1.12.0)*

The login page signs in by **username** only, ignoring case. A username is 3–255 characters from `A-Z a-z 0-9 _ . @ -`.

CPM gives each account a username made from its email address:

- The lowercased email, when it fits those rules.
- Otherwise, each run of other characters becomes `-`: `alice+cpm@example.com` → `alice-cpm@example.com`, `+alice@example.com` → `-alice@example.com`.
- When the result is already another account's username or email, `-2`, `-3`, … is added before the `@` (e.g. `alice-2@example.com`).

When usernames are given out:

- **New accounts** created on the Users page or with `POST /api/v1/users` get one when they are created.
- **Accounts with a password whose stored username the login page cannot use** get one on startup, logged as `Gave user <id> the sign-in username <username>`, and whenever their password or profile is changed. Older releases could store an email containing `+`, or a mixed-case username. Working usernames are never changed.
- **OAuth-only accounts** get one when they set a password.

The username is shown as **Sign-in username** on the Profile page, next to the email on the Users page when the two differ, and as `username` in `/api/v1/users` responses. Tell users whose username differs from their email.

The forward-auth portal's credential form does not use sign-in usernames; see [[Feature Guide Forward Auth#login-methods]].

If every candidate is taken, the Profile page says that no username could be made from the email address and asks the user to have an administrator change their email address.

A user who set a password on an older release may see *"Your password cannot be used on the sign-in page yet. Change it once here to enable password sign-in."* on the Profile page. Changing the password once fixes it.

---

## Groups

Groups organise users for forward auth access control.

### Create a group

1. Open **Groups** in the sidebar.
2. Click **New Group**.
3. Name the group and add members.
4. Click **Create**.

### Use groups for access control

When enabling forward auth on a proxy host, select groups in the access list. All members of those groups gain access.

See [[Feature Guide Forward Auth]] for details.

---

## Default Accounts

The initial admin account (the primary admin, user id 1) is created from environment variables:

```bash
ADMIN_USERNAME=admin
ADMIN_PASSWORD=<choose-your-own: 12+ chars, upper, lower, digit, symbol>
```

`ADMIN_USERNAME` should be 3–255 characters from `A-Z a-z 0-9 _ . @ -`; the login page refuses other usernames and ignores case. In production, the web container refuses to start when `ADMIN_PASSWORD` is `admin`, does not meet the password policy, or is an example password from the documentation or an earlier `.env.example` (*"ADMIN_PASSWORD is an example value from the documentation; choose your own password"*, since the release after v1.12.0).

### Changing and recovering the admin password

*(since the release after v1.12.0)*

The environment credentials are applied when the admin account is created and whenever `ADMIN_USERNAME` or `ADMIN_PASSWORD` change, no longer on every start. A password changed in the UI is therefore kept across restarts.

To recover a lost admin password, change `ADMIN_PASSWORD` (or `ADMIN_USERNAME`) and recreate the web container with `docker compose up -d` (`docker compose restart` keeps the old values). This:

- resets the primary admin's password,
- restores its **admin** role,
- re-activates it if it was disabled, and
- when the password changed, signs out all of its dashboard and forward-auth sessions.

On the first start after upgrading from v1.12.0 or earlier, a stored admin password that differs from `ADMIN_PASSWORD` (and is not `admin` or a documented example) is kept, since it was probably changed in the UI. A warning starting with `ADMIN_PASSWORD differs from the stored admin password; keeping the stored password…` is logged. Change `ADMIN_PASSWORD` again and recreate the web container to force it. A changed `ADMIN_USERNAME` is still applied on that start.

---

## OAuth Users

When OAuth is enabled:
- New OAuth identities create users only when `AUTH_ALLOW_OAUTH_REGISTRATION=true`; it is disabled by default. Since the release after v1.12.0, this also holds when the sign-in request asks for sign-up.
- OAuth-created users receive the **user** role, unless `AUTH_ALLOW_OAUTH_ROLE_FROM_CLAIMS=true` lets the IdP's claims set it.
- Admins can promote OAuth users to any role from the Users page.
- OAuth users can also set a password from their Profile page for credential-based login. This requires a recent sign-in and gives them a sign-in username (see [First password for an OAuth-only account](#first-password-for-an-oauth-only-account)).
- Unlinking OAuth from the Profile page requires a working username/password sign-in (since the release after v1.12.0). Users who set a password on an older release must change it once before the **Unlink OAuth Account** button appears.
- Disabling an OAuth user prevents both OAuth and credential login.

See [[OAuth Authentication Setup]] for account creation, linking and unlinking.

---

## API Access

User management is available via the REST API (admin only, except that any user can read their own record with `GET /api/v1/users/:id`):

- `GET /api/v1/users` — List all users
- `GET /api/v1/users/:id` — Get a specific user
- `POST /api/v1/users` — Create a new user (the password must meet the [password policy](#password-policy))
- `PUT /api/v1/users/:id` — Update role, status, name, email
- `DELETE /api/v1/users/:id` — Delete a user and the rows listed under [Delete a user](#delete-a-user)

Responses never include the password hash. Since the release after v1.12.0 they include the sign-in `username`.

See the interactive API docs at `/api-docs` for full request/response schemas.

### Better Auth self-service endpoints

*(since the release after v1.12.0)*

Profile, password and account changes go through CPM's own routes (the Profile page and `/api/v1/`), which apply the password policy and write audit log entries. The Better Auth endpoints that would bypass them are disabled:

- `/api/auth/update-user`
- `/api/auth/change-password`
- `/api/auth/change-email`
- `/api/auth/delete-user`
- `/api/auth/unlink-account`
- `/api/auth/update-session`
- `/api/auth/verify-password`
- `/api/auth/is-username-available`

Among other things, users can no longer rename themselves this way. Their name feeds the forward-auth `X-CPM-User` header.

---

## Related Documentation

- [[Feature Guide Forward Auth]] - Forward auth portal and per-host access
- [[OAuth Authentication Setup]] - Configure OAuth providers
- [[Feature Guide REST API]] - API tokens and endpoints
- [[Security Configuration]] - Production security hardening
- [[Feature Guide Audit Log]] - Track user and configuration changes

---

**Need help?** [Open an issue](https://github.com/fuomag9/caddy-proxy-manager/issues).
