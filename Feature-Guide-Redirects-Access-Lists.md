# Feature Guide: Redirects & Access Lists

HTTP redirects, maintenance pages, and basic auth.

## Table of Contents

1. [Redirects](#redirects)
2. [Dead Hosts](#dead-hosts)
3. [Access Lists](#access-lists)
4. [Combining Features](#combining-features)

---

## Redirects

HTTP redirects send users from one URL to another automatically.

### Use Cases

- Redirect www to non-www (or vice versa)
- Migrate domains
- Enforce HTTPS
- Short URLs
- Legacy URL support

### Creating a Redirect

**Step 1: Navigate to Redirects**
1. Click "Redirects" in the navigation menu
2. Click "Add Redirect"

**Step 2: Configure**
- **Source Domain:** Domain to redirect from (e.g., `old.example.com`)
- **Target URL:** Where to redirect to (e.g., `https://new.example.com`)
- **Redirect Type:** 301 (permanent) or 302 (temporary)

**Step 3: Save**

### Redirect Types

#### 301 Permanent Redirect

**When to use:**
- Permanent domain change
- SEO: Transfer page rank to new URL
- www to non-www (or vice versa)
- HTTP to HTTPS

**Example:**
```
Source: old.example.com
Target: https://new.example.com
Type: 301
```

**SEO impact:**
- Search engines update index
- Page rank transferred
- Old URL eventually delisted

#### 302 Temporary Redirect

**When to use:**
- Temporary maintenance page
- A/B testing
- Seasonal redirects
- Keep old URL indexed

**Example:**
```
Source: special-offer.example.com
Target: https://example.com/current-offer
Type: 302
```

**SEO impact:**
- Search engines keep old URL indexed
- No page rank transfer
- Reversible without SEO penalty

### Redirect Examples

#### Example 1: www to non-www

```
Source: www.example.com
Target: https://example.com
Type: 301
```

**Result:**
- `http://www.example.com/path` → `https://example.com/path`
- `https://www.example.com/page` → `https://example.com/page`

#### Example 2: Domain Migration

```
Source: old-domain.com
Target: https://new-domain.com
Type: 301
```

#### Example 3: Short URL

```
Source: short.ly
Target: https://example.com/very/long/path/to/content
Type: 301
```

### Path Preservation

By default, Caddy preserves the request path:

**Configuration:**
```
Source: old.example.com
Target: https://new.example.com
```

**Behavior:**
- `old.example.com/page1` → `https://new.example.com/page1`
- `old.example.com/blog/post` → `https://new.example.com/blog/post`

**To redirect everything to a specific path:**

Currently requires manual Caddyfile edit (future UI feature).

---

## Dead Hosts

Dead hosts serve a custom HTML page, useful for maintenance or "coming soon" pages.

### Use Cases

- Site under maintenance
- Coming soon pages
- Service unavailable page
- Planned downtime notice

### Creating a Dead Host

**Step 1: Navigate to Dead Hosts**
1. Click "Dead Hosts" in the navigation menu
2. Click "Add Dead Host"

**Step 2: Configure**
- **Domain:** Domain to serve the page on
- **Status Code:** HTTP status code (503 for maintenance)
- **HTML Content:** Custom HTML to display

**Step 3: Save**

### Status Codes

#### 503 Service Unavailable (Recommended)

**Use for:**
- Temporary maintenance
- Planned downtime
- Service issues

**SEO impact:**
- Search engines understand temporary issue
- Page remains indexed
- No negative ranking impact

#### 410 Gone

**Use for:**
- Permanently removed content
- Decommissioned service

**SEO impact:**
- Page removed from search index
- Use carefully - permanent signal

#### 200 OK

**Use for:**
- Coming soon pages
- Placeholder sites

**SEO impact:**
- Normal page indexing

### HTML Examples

#### Example 1: Simple Maintenance Page

```html
<!DOCTYPE html>
<html>
<head>
  <title>Under Maintenance</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      text-align: center;
      padding: 50px;
    }
  </style>
</head>
<body>
  <h1>Under Maintenance</h1>
  <p>We'll be back shortly!</p>
  <p>Check back in a few hours.</p>
</body>
</html>
```

#### Example 2: Coming Soon

```html
<!DOCTYPE html>
<html>
<head>
  <title>Coming Soon</title>
  <style>
    body {
      background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
      color: white;
      font-family: 'Arial', sans-serif;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      margin: 0;
    }
    .container {
      text-align: center;
    }
    h1 {
      font-size: 3em;
      margin: 0;
    }
    p {
      font-size: 1.2em;
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>Coming Soon</h1>
    <p>Something awesome is in the works!</p>
    <p>Stay tuned.</p>
  </div>
</body>
</html>
```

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

### Redirect + Access Control

Currently, you cannot apply access list to redirects.

**Workaround:**
Use proxy host with access list instead of redirect.

### Dead Host + Redirect

Not applicable - mutually exclusive.

### Multiple Access Lists

**Scenario:** Different services with different authentication

**Solution:**
1. Create multiple access lists
2. Apply appropriate list to each proxy host

**Example:**
- Admin panel → Admin Access List
- Developer tools → Developer Access List
- Public API → No access list

---

## Troubleshooting

### Redirect Loop

**Symptom:** Browser shows "too many redirects"

**Cause:**
- Redirect chain loop
- www → non-www → www

**Solution:**
1. Check redirect configuration
2. Ensure single redirect direction
3. Remove conflicting redirects

### Authentication Dialog Keeps Appearing

**Symptom:** Browser asks for credentials repeatedly

**Cause:**
- Wrong username/password
- Access list not saved properly

**Solution:**
1. Verify access list configuration
2. Check credentials (case-sensitive)
3. Try different browser (clear cache)

### Dead Host Not Showing

**Symptom:** Shows Caddy default page or error

**Cause:**
- Dead host not saved
- Domain conflict with proxy host

**Solution:**
1. Verify dead host saved correctly
2. Remove any conflicting proxy hosts
3. Restart Caddy:
   ```bash
   docker compose restart caddy
   ```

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
