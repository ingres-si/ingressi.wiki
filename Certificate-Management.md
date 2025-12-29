# Certificate Management

SSL/TLS certificates in Caddy Proxy Manager.

## Table of Contents

1. [How Certificates Work](#how-certificates-work)
2. [Automatic Certificates (ACME)](#automatic-certificates-acme)
3. [DNS-01 Challenge](#dns-01-challenge)
4. [Custom Certificates](#custom-certificates)
5. [Certificate Renewal](#certificate-renewal)
6. [Wildcard Certificates](#wildcard-certificates)
7. [Security Considerations](#security-considerations)

---

## How Certificates Work

Caddy automatically gets Let's Encrypt certificates for your proxy hosts. Just add a domain, and Caddy handles the rest.

Three ways to get certificates:
1. **Automatic ACME** - Let's Encrypt via HTTP-01 or TLS-ALPN-01 (most common)
2. **DNS-01 challenge** - For wildcard certs via Cloudflare
3. **Custom import** - Upload your own (internal CA, purchased certs, etc.)

---

## Automatic Certificates (ACME)

### How It Works

Caddy automatically obtains certificates from Let's Encrypt for all proxy hosts:

1. User creates proxy host with domain (e.g., `app.example.com`)
2. Caddy initiates ACME challenge with Let's Encrypt
3. Let's Encrypt verifies domain ownership
4. Certificate issued and installed automatically
5. Certificate renewed automatically before expiration

### Requirements

- Domain must point to your server's public IP
- Ports 80 and 443 must be accessible from internet
- Valid ACME email configured in Settings

### Configuration

**Set ACME email in Settings:**

1. Navigate to Settings → General
2. Set "ACME Email" to your email address
3. Save

This email is used for:
- Let's Encrypt account registration
- Certificate expiration notifications (backup)
- Important security announcements

### Supported Challenge Types

**HTTP-01 Challenge (default):**
- Port 80 must be accessible
- Works for single domains
- No wildcard support

**TLS-ALPN-01 Challenge:**
- Port 443 must be accessible
- Works for single domains
- No wildcard support

**DNS-01 Challenge:**
- Requires Cloudflare API integration
- Supports wildcard certificates
- No port requirements
- See [[Cloudflare DNS Configuration]]

---

## DNS-01 Challenge

### What is DNS-01?

DNS-01 challenge proves domain ownership by creating a TXT record in DNS, rather than serving files over HTTP.

### Benefits

- **Wildcard certificates:** `*.example.com`
- **No port requirements:** Works behind firewall
- **Internal servers:** No public HTTP/HTTPS needed
- **Multiple subdomains:** One cert for all

### Configuration

See [[Cloudflare DNS Configuration]] for complete setup guide.

**Quick steps:**
1. Create Cloudflare API token with Zone.DNS:Edit permissions
2. Configure in Settings → Cloudflare
3. Create proxy hosts with wildcard domains

---

## Custom Certificates

### When to Use Custom Certificates

- Internal Certificate Authority (CA)
- Purchased SSL certificates
- Long-lived certificates
- Specific certificate requirements
- Air-gapped environments

### Importing Custom Certificates

**Step 1: Navigate to Certificates Page**

1. Log in to Caddy Proxy Manager
2. Click "Certificates" in the menu

**Step 2: Create Custom Certificate**

1. Click "Add Certificate"
2. Fill in details:
   - **Domain:** Domain name (e.g., `app.example.com`)
   - **Certificate:** Paste PEM-encoded certificate
   - **Private Key:** Paste PEM-encoded private key
   - **Chain (optional):** Intermediate certificates

**Step 3: Save**

Certificate is stored in database and available for proxy hosts.

### Certificate Formats

**Accepted formats:**
- PEM (Privacy Enhanced Mail) - Base64 encoded
- Text format with `-----BEGIN CERTIFICATE-----` header

**Example certificate:**
```
-----BEGIN CERTIFICATE-----
MIIFBzCCAu+gAwIBAgIUKWQrVRj...
...
-----END CERTIFICATE-----
```

**Example private key:**
```
-----BEGIN PRIVATE KEY-----
MIIEvQIBADANBgkqhkiG9w0BAQE...
...
-----END PRIVATE KEY-----
```

### Chain Certificates

For intermediate certificates:

1. Include full chain in certificate field, OR
2. Use separate "Chain" field

**Order:**
1. Server certificate (your domain)
2. Intermediate certificate(s)
3. Root certificate (optional)

---

## Certificate Renewal

### Automatic Renewal

**ACME certificates:**
- Renewed automatically by Caddy
- Renewal starts 30 days before expiration
- Multiple retry attempts if renewal fails
- Zero downtime during renewal

**Custom certificates:**
- NOT renewed automatically
- You must update before expiration
- Caddy does not track expiration for custom certs

### Monitoring Renewal

**Check certificate expiration:**

```bash
# Via OpenSSL
echo | openssl s_client -connect your-domain.com:443 2>/dev/null | \
  openssl x509 -noout -dates

# Via browser
Click padlock → View certificate → Expiration date
```

**Check Caddy logs:**
```bash
docker compose logs caddy | grep -i renew
```

### Manual Renewal

**Force ACME renewal:**
Caddy handles this automatically. To force renewal:

1. Delete certificate from Caddy data directory:
   ```bash
   docker compose exec caddy rm -rf /data/caddy/certificates/acme-v02.api.letsencrypt.org-directory/
   ```

2. Restart Caddy:
   ```bash
   docker compose restart caddy
   ```

Caddy will obtain new certificate on next request.

---

## Wildcard Certificates

### What are Wildcard Certificates?

Wildcard certificates cover a domain and all its subdomains:

- Certificate for: `*.example.com`
- Covers: `app.example.com`, `api.example.com`, `dashboard.example.com`, etc.
- Does NOT cover: `example.com` (root domain) - requires separate cert

### Obtaining Wildcard Certificates

**Requirements:**
- DNS-01 challenge (only method for wildcards)
- Cloudflare DNS integration
- See [[Cloudflare DNS Configuration]]

**Steps:**

1. Configure Cloudflare API in Settings
2. Create proxy host with wildcard domain:
   - Domain: `*.example.com`
3. Caddy automatically requests wildcard cert via DNS-01

### Benefits

- Single certificate for all subdomains
- No per-subdomain certificate management
- Faster deployment of new services
- Reduced Let's Encrypt rate limit usage

### Limitations

- Requires DNS-01 challenge
- Cloudflare only (currently)
- Doesn't cover root domain (`example.com`)
- Security: Single key compromise affects all subdomains

---

## Security Considerations

### Private Key Storage

**IMPORTANT SECURITY WARNING:**

Certificate private keys are stored **unencrypted** in the SQLite database.

**Implications:**
- Anyone with database access can extract private keys
- Backup files contain unencrypted keys
- Not suitable for high-security environments

**Mitigation:**
- Encrypt database backups
- Restrict database file permissions: `chmod 600 data/*.db`
- Use short-lived certificates (Let's Encrypt 90-day certs)
- Rotate certificates regularly
- Consider HSM (Hardware Security Module) for critical deployments

### Caddy Certificate Storage

**ACME certificates:**
- Stored by Caddy in `/data/caddy/certificates/`
- Account keys encrypted by Caddy
- Automatically managed

**Custom certificates:**
- Stored in Caddy Proxy Manager database
- Unencrypted
- Manually managed

### Certificate Permissions

**Recommended file permissions:**

```bash
# Database containing custom cert private keys
chmod 600 data/caddy-proxy-manager.db

# Caddy data directory
chmod 700 caddy-data

# Caddy config directory
chmod 700 caddy-config
```

### Certificate Validation

Caddy validates:
- Certificate and private key match
- Certificate is valid (not expired)
- Certificate chain is complete

Application does NOT validate:
- Certificate revocation status (OCSP)
- Certificate transparency logs
- Certificate Authority Authorization (CAA) records

---

## Internal CA Certificates

### Using Internal Certificate Authority

For internal networks with private CA:

**Step 1: Generate Internal Certificate**

Using your internal CA, generate:
- Certificate for domain
- Private key
- CA certificate chain

**Step 2: Import to Caddy Proxy Manager**

1. Navigate to Certificates
2. Add custom certificate
3. Include full chain (intermediate + root CA)

**Step 3: Configure Proxy Host**

1. Create proxy host with domain
2. Select custom certificate

**Step 4: Trust CA on Clients**

Clients must trust your internal CA root certificate:

- **Windows:** Import to Trusted Root Certification Authorities
- **macOS:** Add to Keychain → System → Always Trust
- **Linux:** Add to `/etc/ssl/certs/` and run `update-ca-certificates`

---

## Let's Encrypt Rate Limits

### Important Limits

- **Certificates per Registered Domain:** 50 per week
- **Duplicate Certificate:** 5 per week
- **Failed Validations:** 5 failures per account, per hostname, per hour

### Avoiding Rate Limits

1. **Use DNS-01 for multiple subdomains:**
   - Get wildcard cert instead of individual certs
   - Reduces certificate count

2. **Test in staging first:**
   - Use Let's Encrypt staging for testing
   - Caddy can be configured to use staging

3. **Don't delete and recreate:**
   - Caddy handles renewals automatically
   - Avoid manual deletion unless necessary

### Rate Limit Reset

- Weekly limits reset every 7 days
- Hourly limits reset every hour
- Use staging environment for testing

---

## Troubleshooting

### Certificate Not Obtained

**Check:**
1. Domain points to correct IP: `dig +short your-domain.com`
2. Ports 80/443 accessible from internet
3. ACME email configured in Settings
4. Caddy logs: `docker compose logs caddy | grep -i acme`

### Certificate Validation Failed

**Common causes:**
- Domain doesn't resolve to server
- Firewall blocking ports 80/443
- DNS propagation not complete
- Let's Encrypt rate limit hit

**Solution:**
- Verify DNS: `nslookup your-domain.com`
- Test port accessibility: `nc -zv your-server-ip 80`
- Wait for DNS propagation (up to 48 hours)
- Check rate limits: [crt.sh](https://crt.sh)

### Custom Certificate Invalid

**Error:** Private key doesn't match certificate

**Solution:**
- Verify key and cert pair:
  ```bash
  # Certificate modulus
  openssl x509 -noout -modulus -in cert.pem | openssl md5

  # Private key modulus
  openssl rsa -noout -modulus -in key.pem | openssl md5

  # Should match
  ```

---

## Related Documentation

- [[Cloudflare DNS Configuration]] - Wildcard certificate setup
- [[Environment Variables Reference]] - CERTS_DIRECTORY variable
- [[Security Configuration]] - Certificate security
- [[Troubleshooting]] - Common certificate issues

---

**Need help?** [Open an issue](https://github.com/fuomag9/caddy-proxy-manager/issues) with certificate details (NO private keys!).
