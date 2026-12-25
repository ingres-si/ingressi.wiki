# Cloudflare DNS Configuration

> **Moved:** Ingressi supports **24 DNS-01 providers**. See **[[DNS Provider Configuration]]** for the full guide and [documentation/certificates.md](https://github.com/ingres-si/ingressi/blob/develop/documentation/certificates.md) for certificate management.

## Quick Setup

1. Open the [Cloudflare Dashboard](https://dash.cloudflare.com) → **Profile → API Tokens → Create Token**.
2. Use the **Edit zone DNS** template (permission: **Zone → DNS → Edit**) and scope it to the relevant zone(s).
3. In Ingressi, open **Certificates → Certificate settings → DNS-01 providers**, choose **Cloudflare**, paste the token into **API Token**, and save.
4. Set **Cloudflare** as the default provider (or pick it per certificate under **Certificates → New managed certificate** / the host's **Certificate** tab).

Token values are encrypted at rest with AES-256-GCM (`SESSION_SECRET`).

## Related Documentation

- [[DNS Provider Configuration]]
- [Certificates (canonical docs)](https://github.com/ingres-si/ingressi/blob/develop/documentation/certificates.md)
- [[Troubleshooting]]
