# Cloudflare DNS Configuration

> **This page has moved.** Caddy Proxy Manager now supports 21 DNS providers, not just Cloudflare.
>
> See **[[DNS Provider Configuration]]** for the full guide, including Cloudflare setup instructions.

## Table of Contents

1. [What DNS-01 Does](#what-dns-01-does)
2. [Prerequisites](#prerequisites)
3. [Creating API Token](#creating-api-token)
4. [Configuration in Settings](#configuration-in-settings)
5. [Using Wildcard Certificates](#using-wildcard-certificates)
6. [Zone ID and Account ID](#zone-id-and-account-id)
7. [API Token vs Global API Key](#api-token-vs-global-api-key)
8. [Rate Limits and Best Practices](#rate-limits-and-best-practices)
9. [Troubleshooting](#troubleshooting)

---

## What DNS-01 Does

Proves you own a domain by creating DNS TXT records instead of serving files over HTTP. This means:
- You get wildcard certificates (`*.example.com`)
- Ports 80/443 don't need to be public
- Works for internal services
- No web server exposed during validation

The flow:
1. Caddy asks Let's Encrypt for a certificate
2. Let's Encrypt gives a challenge token
3. Caddy uses Cloudflare's API to create a TXT record
4. Let's Encrypt checks the DNS record
5. Certificate issued, DNS record cleaned up

---

## Prerequisites

### Requirements

- Cloudflare account (free tier works)
- Domain managed by Cloudflare DNS
- Cloudflare API token with DNS permissions

### Verify Domain in Cloudflare

1. Log in to [Cloudflare Dashboard](https://dash.cloudflare.com)
2. Verify your domain is listed and active
3. DNS tab should show your domain's records

---

## Creating API Token

### Step 1: Navigate to API Tokens

1. Log in to [Cloudflare Dashboard](https://dash.cloudflare.com)
2. Click your profile icon (top right)
3. Select "My Profile"
4. Click "API Tokens" tab
5. Click "Create Token"

### Step 2: Select Template or Create Custom

**Option A: Use Template (Recommended)**

1. Find "Edit zone DNS" template
2. Click "Use template"

**Option B: Create Custom Token**

1. Click "Create Custom Token"
2. Configure permissions (see below)

### Step 3: Configure Token Permissions

**Required permission:**
- **Zone** → **DNS** → **Edit**

**Configuration:**

```
Token name: Caddy Proxy Manager
Permissions:
  Zone - DNS - Edit
Zone Resources:
  Include - Specific zone - example.com
  (Or "All zones" if managing multiple domains)
```

**Optional but recommended:**
- Client IP Address Filtering (add your server IP)
- TTL (set expiration date for security)

### Step 4: Create and Copy Token

1. Click "Continue to summary"
2. Review permissions
3. Click "Create Token"
4. **IMPORTANT:** Copy the token immediately (shown only once)

**Token format:**
```
your-cloudflare-api-token
```

---

## Configuration in Settings

### Step 1: Navigate to Settings

1. Log in to Caddy Proxy Manager
2. Click "Settings" in the menu
3. Select "Cloudflare" tab

### Step 2: Enter API Token

**Required:**
- **API Token:** Paste the token created above

**Optional:**
- **Zone ID:** Improves performance (recommended)
- **Account ID:** For organization accounts

### Step 3: Get Zone ID (Optional)

**From Cloudflare Dashboard:**

1. Select your domain
2. Scroll down in Overview tab (right sidebar)
3. Find "Zone ID" under "API" section
4. Copy and paste into Caddy Proxy Manager

**Example Zone ID:**
```
a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6
```

### Step 4: Get Account ID (Optional)

**From Cloudflare Dashboard:**

1. Click profile icon → My Profile
2. Click "Account Home"
3. Find "Account ID" in right sidebar
4. Copy and paste into Caddy Proxy Manager

### Step 5: Save Configuration

1. Click "Save" in Settings
2. Verify success message

---

## Using Wildcard Certificates

### Creating Wildcard Proxy Host

**Step 1: Navigate to Proxy Hosts**

1. Click "Proxy Hosts" in menu
2. Click "Add Proxy Host"

**Step 2: Configure Domain**

- **Domain:** `*.example.com` (note the asterisk)
- **Upstream:** Your service (e.g., `http://192.168.1.100:8080`)

**Step 3: Save**

Caddy will automatically:
1. Request wildcard certificate via DNS-01
2. Create DNS TXT record in Cloudflare
3. Wait for validation
4. Obtain certificate
5. Remove DNS record

**Step 4: Verify Certificate**

Check Caddy logs:
```bash
docker compose logs caddy | grep -i dns
docker compose logs caddy | grep -i certificate
```

### What Wildcard Covers

**`*.example.com` covers:**
- `app.example.com` ✅
- `api.example.com` ✅
- `dashboard.example.com` ✅
- `anything.example.com` ✅

**Does NOT cover:**
- `example.com` ❌ (root domain)
- `sub.app.example.com` ❌ (nested subdomain)

**For root domain:**
Create separate proxy host with `example.com`

---

## Zone ID and Account ID

### Why Provide Zone ID?

**Performance benefits:**
- Faster API calls (no zone lookup needed)
- Reduced API rate limit usage
- More reliable DNS updates

**When required:**
- Multiple domains in same account
- Organization accounts
- Large number of zones

### Why Provide Account ID?

**Organization accounts:**
- Required for enterprise Cloudflare
- Multi-user account management
- Advanced permissions

**Personal accounts:**
- Usually NOT required
- Leave blank if unsure

---

## API Token vs Global API Key

### API Token (Recommended) ✅

**Pros:**
- Scoped permissions (DNS only)
- Can be revoked independently
- Supports IP filtering
- Can set expiration
- Best security practice

**Cons:**
- Requires manual creation

### Global API Key (NOT Recommended) ❌

**Pros:**
- Pre-exists in account
- Easy to find

**Cons:**
- Full account access (dangerous)
- Cannot be scoped to DNS
- Single key for all services
- Security risk if compromised

**DO NOT use Global API Key** - always create scoped API token.

---

## Rate Limits and Best Practices

### Cloudflare API Rate Limits

- **DNS API:** 1,200 requests per 5 minutes
- Usually not an issue for Caddy usage
- Exceeded only with many simultaneous certificate requests

### Best Practices

1. **Use Zone ID** to reduce API calls
2. **Don't delete and recreate** proxy hosts frequently
3. **Batch certificate renewals** (Caddy handles this)
4. **Monitor API usage** in Cloudflare dashboard

### Security Best Practices

1. **Use scoped API token** (not Global API Key)
2. **Add IP filtering** to token (restrict to your server IP)
3. **Set token expiration** (rotate every 90-180 days)
4. **Store token securely** (chmod 600 .env)
5. **Revoke compromised tokens** immediately in Cloudflare

### Token Storage in CPM

CPM stores the API token encrypted with a key derived from `SESSION_SECRET`, like the other DNS provider secrets. Since the release after v1.12.0 this also covers the legacy `cloudflare` setting: the token is encrypted when saved (including through `PUT /api/v1/settings/cloudflare`), and a token stored in plaintext by an older release, or copied in plaintext into **Settings → DNS Providers** by the legacy migration, is encrypted on the next start. See [[DNS Provider Configuration#credential-storage]].

---

## Troubleshooting

### API Token Invalid

**Error:** `Invalid API token`

**Solutions:**

1. **Verify token is correct:**
   - No extra spaces
   - Copied completely
   - Not expired

2. **Check token permissions:**
   - Must have Zone → DNS → Edit
   - Zone must match your domain

3. **Test token manually:**
   ```bash
   curl -X GET "https://api.cloudflare.com/client/v4/zones" \
     -H "Authorization: Bearer YOUR_API_TOKEN"
   ```

4. **Recreate token** if needed

---

### DNS Challenge Failed

**Error:** `DNS challenge failed` or `TXT record not found`

**Solutions:**

1. **Check Zone ID:**
   - Verify Zone ID matches domain in Cloudflare
   - Try without Zone ID first

2. **Verify DNS propagation:**
   ```bash
   dig _acme-challenge.example.com TXT
   ```

3. **Check Cloudflare DNS settings:**
   - Domain status: Active
   - DNS management: Enabled

4. **Wait for propagation:**
   - DNS changes can take 1-5 minutes
   - Cloudflare is usually fast (seconds)

5. **Check Caddy logs:**
   ```bash
   docker compose logs caddy | grep -i cloudflare
   docker compose logs caddy | grep -i dns
   ```

---

### Rate Limit Exceeded

**Error:** `Cloudflare API rate limit exceeded`

**Solutions:**

1. **Wait 5 minutes** (rate limit window)
2. **Reduce certificate requests:**
   - Use wildcard cert instead of individual certs
   - Don't recreate proxy hosts repeatedly
3. **Add Zone ID** to reduce API calls

---

### Permission Denied

**Error:** `Permission denied` or `Insufficient permissions`

**Solutions:**

1. **Verify token has correct permissions:**
   - Zone → DNS → Edit ✅
   - Not just Zone → DNS → Read

2. **Check zone selection:**
   - Token must have access to specific zone
   - Or "All zones" permission

3. **Recreate token** with correct permissions

---

### Token Expired

**Error:** `API token expired`

**Solutions:**

1. **Create new token** in Cloudflare
2. **Update Settings** with new token
3. **Consider longer TTL** or no expiration for production

---

### Wildcard Certificate Not Working

**Symptom:** Individual certs work, wildcard doesn't

**Solutions:**

1. **Verify Cloudflare configured:**
   - API token in Settings
   - Token has DNS edit permission

2. **Check domain format:**
   - Use `*.example.com` not `example.com/*`
   - Asterisk at beginning only

3. **DNS-01 required for wildcards:**
   - HTTP-01 cannot obtain wildcard certs
   - Cloudflare API must be configured

4. **Check logs for specific error:**
   ```bash
   docker compose logs caddy | grep -i wildcard
   ```

---

## Testing Configuration

### Verify API Token Works

```bash
# List zones
curl -X GET "https://api.cloudflare.com/client/v4/zones" \
  -H "Authorization: Bearer YOUR_API_TOKEN" \
  -H "Content-Type: application/json"

# Should return your zones with success: true
```

### Test DNS Record Creation

```bash
# Create test TXT record
curl -X POST "https://api.cloudflare.com/client/v4/zones/ZONE_ID/dns_records" \
  -H "Authorization: Bearer YOUR_API_TOKEN" \
  -H "Content-Type: application/json" \
  --data '{"type":"TXT","name":"_test","content":"test-value","ttl":120}'

# Delete test record
curl -X DELETE "https://api.cloudflare.com/client/v4/zones/ZONE_ID/dns_records/RECORD_ID" \
  -H "Authorization: Bearer YOUR_API_TOKEN"
```

### Verify Certificate Obtained

After creating wildcard proxy host:

```bash
# Check Caddy obtained cert
docker compose exec caddy ls -la /data/caddy/certificates/

# Should see acme-v02.api.letsencrypt.org-directory/
```

---

## Related Documentation

- [[Certificate Management]] - General certificate guide
- [[Environment Variables Reference]] - Configuration variables
- [[Security Configuration]] - Token security
- [[Troubleshooting]] - Common issues

---

**Need help?** [Open an issue](https://github.com/fuomag9/caddy-proxy-manager/issues) with error details (NO API tokens!).
