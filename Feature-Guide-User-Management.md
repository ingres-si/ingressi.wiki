# Feature Guide: User Management & Roles

Manage user accounts, roles, and access from the admin dashboard.

## Table of Contents

1. [User Roles](#user-roles)
2. [Users Page](#users-page)
3. [Managing Users](#managing-users)
4. [Groups](#groups)
5. [Default Accounts](#default-accounts)
6. [OAuth Users](#oauth-users)
7. [API Access](#api-access)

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
| Create and manage API tokens | No | No | Yes |
| Access the REST API (`/api/v1/`) | No | No | Yes |

### Role descriptions

- **Viewer** — Can log in and access forward-auth-protected apps they've been granted. Cannot see or change any configuration.
- **User** — Same as Viewer. Intended for users who only need forward auth access.
- **Admin** — Full access to all features, settings, and the REST API.

New users (including OAuth sign-ups) default to the **user** role.

---

## Users Page

The Users page is available to admins at **Users** in the sidebar.

Features:
- **Search** — Filter users by name, email, or username
- **User count** — Shows total matching users
- **Inline editing** — Edit role, status, display name, and email without leaving the page
- **Status management** — Disable or re-enable accounts
- **Deletion** — Permanently remove user accounts

---

## Managing Users

### Create a user

Admins can create new users directly from the Users page:

1. Click **Create User** (top right of the Users page).
2. Fill in the form: display name, email, username, password, and role.
3. Click **Create**.

The new user can immediately log in with the provided credentials.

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
3. The user and all their linked OAuth accounts are permanently removed.

### Safety guards

- You cannot change your own role or status (prevents accidental lockout).
- You cannot delete your own account.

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

The initial admin account is created from environment variables:

```bash
ADMIN_USERNAME=admin
ADMIN_PASSWORD=YourStr0ng-P@ssw0rd123!
```

This account always has the **admin** role and cannot be downgraded.

---

## OAuth Users

When OAuth is enabled:
- New OAuth identities create users only when `AUTH_ALLOW_OAUTH_REGISTRATION=true`; it is disabled by default.
- OAuth-created users receive the **user** role by default.
- Admins can promote OAuth users to any role from the Users page.
- OAuth users can also set a password from their Profile page for credential-based login.
- Disabling an OAuth user prevents both OAuth and credential login.

---

## API Access

User management is available via the REST API (admin only):

- `GET /api/v1/users` — List all users
- `GET /api/v1/users/:id` — Get a specific user
- `POST /api/v1/users` — Create a new user
- `PUT /api/v1/users/:id` — Update role, status, name, email
- `DELETE /api/v1/users/:id` — Delete a user

See the interactive API docs at `/api-docs` for full request/response schemas.

---

## Related Documentation

- [[Feature Guide Forward Auth]] - Forward auth portal and per-host access
- [[OAuth Authentication Setup]] - Configure OAuth providers
- [[Security Configuration]] - Production security hardening
- [[Feature Guide Audit Log]] - Track user and configuration changes

---

**Need help?** [Open an issue](https://github.com/fuomag9/caddy-proxy-manager/issues).
