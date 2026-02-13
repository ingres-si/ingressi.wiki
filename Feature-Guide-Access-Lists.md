# Feature Guide: Access Lists

HTTP basic authentication for protecting services.

## Table of Contents

1. [Access Lists](#access-lists)
2. [Combining Features](#combining-features)
3. [Troubleshooting](#troubleshooting)

---

## Access Lists

Access lists provide HTTP basic authentication to protect services.

### Use Cases

- Protect admin interfaces
- Restrict access to development sites
- Add authentication to legacy apps without login
- Simple access control

### Creating an Access List

**Step 1: Navigate to Access Lists**
1. Click "Access Lists" in the navigation menu
2. Click "Add Access List"

**Step 2: Configure**
- **Name:** Descriptive name (e.g., "Admin Access")
- **Username:** Login username
- **Password:** Login password (will be hashed)

**Step 3: Save**

**Step 4: Apply to Proxy Host**
1. Edit proxy host
2. Select access list from dropdown
3. Save

### How It Works

1. User visits protected domain
2. Browser shows authentication dialog
3. User enters username/password
4. If correct, access granted
5. Credentials cached by browser

### Security Considerations

**HTTP Basic Auth limitations:**
- Credentials sent with every request (use HTTPS!)
- No logout mechanism (except close browser)
- No rate limiting built-in
- Simple but not as secure as OAuth

**Best practices:**
- Always use HTTPS (Caddy provides this automatically)
- Use strong passwords
- Consider OAuth for better security
- Combine with IP restrictions (future feature)

### Multiple Users

**Current limitation:**
- One username/password per access list
- Multi-user support planned for future

**Workaround:**
- Create multiple access lists
- Or use OAuth for multi-user

### Access List Examples

#### Example 1: Protect Admin Panel

**Access List:**
```
Name: Admin Access
Username: admin
Password: your-strong-password
```

**Proxy Host:**
```
Domain: admin.example.com
Upstream: http://admin-panel:8080
Access List: Admin Access
```

**Result:**
- Users must authenticate before accessing admin panel
- Credentials: admin / your-strong-password

#### Example 2: Development Site

**Access List:**
```
Name: Development Access
Username: developer
Password: your-dev-password
```

**Proxy Host:**
```
Domain: dev.example.com
Upstream: http://dev-app:3000
Access List: Development Access
```

---

## Combining Features

### Multiple Access Lists

**Scenario:** Different services with different authentication

**Solution:**
1. Create multiple access lists
2. Apply appropriate list to each proxy host

**Example:**
- Admin panel -> Admin Access List
- Developer tools -> Developer Access List
- Public API -> No access list

---

## Troubleshooting

### Authentication Dialog Keeps Appearing

**Symptom:** Browser asks for credentials repeatedly

**Cause:**
- Wrong username/password
- Access list not saved properly

**Solution:**
1. Verify access list configuration
2. Check credentials (case-sensitive)
3. Try different browser (clear cache)

### Access List Not Working

**Symptom:** Can access without authentication

**Cause:**
- Access list not applied to proxy host
- Configuration not updated

**Solution:**
1. Edit proxy host
2. Select access list
3. Save
4. Verify in audit log

---

## Related Documentation

- [[Feature Guide Proxy Hosts]] - Reverse proxy configuration
- [[Security Configuration]] - Authentication security
- [[Certificate Management]] - HTTPS for security
- [[Troubleshooting]] - Common issues

---

**Need help?** [Open an issue](https://github.com/fuomag9/caddy-proxy-manager/issues) with your configuration details.
