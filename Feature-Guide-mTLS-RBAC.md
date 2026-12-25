# Feature Guide: mTLS & Client Certificate RBAC

> **Canonical reference:** This page is a summary. Full documentation lives in [documentation/certificates.md](https://github.com/ingres-si/ingressi/blob/develop/documentation/certificates.md#certificate-authorities).

## Key Capabilities

- **Built-in internal CA:** Issue and revoke client certificates directly from Ingressi and assign them to roles.
- **Path-based mTLS RBAC:** Restrict specific host paths to chosen client certificate roles.
- **Trust by Certificate Authority:** Each proxy host's mTLS **Trust** switch accepts either specific roles/certificates **or** any client certificate signed by an imported CA (such as Cloudflare's Authenticated Origin Pull CA).
- Revoking a certificate from an internal CA takes effect immediately; CA private keys remain encrypted on the master.

## Related Documentation

- [Certificates & CAs (canonical docs)](https://github.com/ingres-si/ingressi/blob/develop/documentation/certificates.md)
- [[Certificate Management]] · [[Feature Guide Proxy Hosts]]
