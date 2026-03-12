# Certificate Management

Manage automatic ACME certificates and imported custom certificates in Caddy Proxy Manager.

## Table of Contents

1. [How Certificates Work](#how-certificates-work)
2. [Certificates Page Overview](#certificates-page-overview)
3. [ACME Certificates](#acme-certificates)
4. [Import Custom Certificates](#import-custom-certificates)
5. [Legacy Managed Certificates](#legacy-managed-certificates)
6. [Renewal and Monitoring](#renewal-and-monitoring)
7. [Security Considerations](#security-considerations)
8. [Troubleshooting](#troubleshooting)

---

## How Certificates Work

Caddy Proxy Manager supports three certificate paths:

1. **Automatic ACME (recommended)**
- Caddy obtains and renews certificates automatically (Let's Encrypt / ZeroSSL)
- Used when a proxy host is set to `Managed by Caddy (Auto)`

2. **Imported custom certificates**
- You provide certificate PEM + private key PEM
- Use for internal CAs, pre-issued wildcard certs, or compliance-driven workflows

3. **Built-in CA certificates**
- Generate your own CA root and issue internal client certificates
- Useful for mTLS or testing without a third-party CA

---

## Certificates Page Overview

The Certificates page has three tabs:

1. **ACME Certificates**
- Proxy hosts currently using automatic certificate management
- Shows domains, issuer, expiry, and host status
- Server-side paginated

2. **Imported Certificates**
- Custom certificates stored in the application database
- Shows issuer, expiry, covered domains, and which hosts use each cert

3. **CA Certificates**
- Internal CA roots you have created
- Issue and manage client certificates signed by each CA
- Download CA cert, issue new client certs, view existing issued certs

---

## ACME Certificates

### What is shown

For each auto-managed proxy host, the table displays:
- Proxy host name
- Domains
- Issuer
- Expiry status (`Expires ...`, `Expired ...`, or `No PEM`)
- Host enabled/disabled state

### Where issuer/expiry data comes from

The web service scans Caddy's certificate files (`.crt`) and parses X.509 metadata.

Default path scanned in the web container:
```
/caddy-data/caddy/certificates
```

In Docker Compose deployments, this is available via a read-only volume mount:
```
caddy-data:/caddy-data:ro
```

For custom deployments, ensure the web process can read Caddy's certificate storage and optionally set:
```
CADDY_CERTS_DIR=/path/to/caddy/certificates
```

### Pagination

ACME table pagination is server-side.

- Default page size: `25`
- URL param: `?page=N`

---

## Import Custom Certificates

Use custom import when ACME is not suitable.

### Import flow

1. Open **Certificates**.
2. Scroll to **Import Custom Certificate**.
3. Provide:
   - **Certificate Name**
   - **Domains** (one per line)
   - **Certificate PEM** (full chain recommended)
   - **Private Key PEM**
4. Click **Import Certificate**.

### Manage imported certs

For each imported certificate, you can:
- Review issuer and expiry
- See covered domains
- See which proxy hosts currently reference it
- Update fields
- Delete the certificate

When editing, keep certificate/key pairs matched.

---

## CA Certificates

The built-in CA lets you create internal certificate authorities and issue client certificates.

### Create a CA

1. Open **Certificates → CA Certificates**.
2. Click **Create CA Certificate**.
3. Provide a name and optional metadata (organization, country, etc.).
4. Click **Create**.

The CA root certificate can be downloaded and installed in browsers or systems that need to trust certificates issued by this CA.

### Issue a Client Certificate

1. Click the menu on a CA row and select **Issue Client Certificate**.
2. Provide a name (used as the Common Name).
3. Click **Issue**.
4. Download the issued certificate and private key — they are not stored server-side after download.

### Manage Issued Certificates

Click **View Issued Certs** on a CA row to list all certificates issued by that CA, including expiry status.

### When to use the built-in CA

- mTLS (mutual TLS) between services inside a trusted network
- Internal testing without purchasing a certificate
- Short-lived client credentials that need to be revoked quickly

---

## Renewal and Monitoring

### ACME certificates

- Renewed automatically by Caddy
- Renewal attempts start before expiration
- No manual renew action is usually required

### Imported certificates

- Not auto-renewed
- You must replace them before expiry

### Operational checks

Caddy logs:
```bash
docker compose logs caddy | grep -i acme
```

Public endpoint check:
```bash
echo | openssl s_client -connect your-domain.com:443 2>/dev/null | openssl x509 -noout -issuer -dates
```

---

## Security Considerations

### Private key storage

Imported private keys are stored in SQLite and are not encrypted at rest by default.

Recommendations:
- Restrict data volume/file permissions
- Encrypt backups
- Rotate imported certificates regularly
- Limit host access to backup artifacts

### Certificate source of truth

- ACME cert material lives in Caddy's data volume
- Imported cert material lives in the app database

---

## Troubleshooting

### ACME row shows `No PEM`

Possible causes:
- Certificate not issued yet
- Web service cannot read Caddy certificate files
- Domain not present in parsed SAN entries

Checks:
1. Confirm Caddy has issued certs for the host
2. Confirm web container has `caddy-data:/caddy-data:ro`
3. If custom deployment, verify `CADDY_CERTS_DIR`

### Certificate issuance fails

Checks:
1. Domain resolves to your public IP
2. Ports `80`/`443` reachable (for HTTP-01/TLS-ALPN-01)
3. DNS provider challenge configured for wildcard use
4. ACME email configured in Settings

### Imported cert rejected or unusable

Verify key/cert match:
```bash
openssl x509 -noout -modulus -in cert.pem | openssl md5
openssl rsa  -noout -modulus -in key.pem  | openssl md5
```

Hashes must match.

---

## Related Documentation

- [[Cloudflare DNS Configuration]]
- [[Feature Guide Proxy Hosts]]
- [[Environment Variables Reference]]
- [[Security Configuration]]
- [[Troubleshooting]]

---

**Need help?** [Open an issue](https://github.com/fuomag9/caddy-proxy-manager/issues) with logs and non-sensitive certificate metadata (never share private keys).
