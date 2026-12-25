# Certificate Management

> **Canonical reference:** This page is a summary. Full documentation lives in [documentation/certificates.md](https://github.com/ingres-si/ingressi/blob/develop/documentation/certificates.md). For DNS-01 provider setup across all 24 providers, see [[DNS Provider Configuration]].

## Key Capabilities

- **Automatic HTTPS (ACME):** Let's Encrypt, ZeroSSL, or a custom ACME directory with optional custom root CA (`/acme-ca/custom-ca-root.pem`).
- **Key type:** Defaults to **ECDSA P-384** (with **RSA 4096** selectable under **Certificates → Certificate settings → Certificate authority** for legacy clients).
- **DNS-01 (24 providers):** Wildcard certificates and internal names, with per-certificate provider selection and per-provider propagation delay/timeout.
- **Issuance diagnostics:** Sanitized last ACME/TLS error from `tls-issuance.log` is displayed on **Certificates**, on the host's **Overview** tab, and under **Needs attention**.
- **Imported certificates:** Upload custom PEM certificates and keys with expiry monitoring and alerting.
- **Internal CA & mTLS:** Issue and revoke client certificates, define role-based path rules, or trust client certificates by CA (e.g. Cloudflare Authenticated Origin Pulls).

## Related Documentation

- [Certificates (canonical docs)](https://github.com/ingres-si/ingressi/blob/develop/documentation/certificates.md)
- [[DNS Provider Configuration]] · [[Feature Guide mTLS RBAC]] · [[Troubleshooting]]
