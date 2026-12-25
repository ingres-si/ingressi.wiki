# DNS Provider Configuration

Get wildcard certificates and validate internal domains without opening ports 80/443 using ACME DNS-01 challenges.

> **Canonical reference:** [documentation/certificates.md](https://github.com/ingres-si/ingressi/blob/develop/documentation/certificates.md) covers certificate lifecycle, issuance errors, key types (ECDSA P-384 default / RSA 4096), and internal CA/mTLS.

## Table of Contents

1. [What DNS-01 Does](#what-dns-01-does)
2. [Supported Providers](#supported-providers)
3. [Configuration in Certificate Settings](#configuration-in-certificate-settings)
4. [Provider Setup Guides](#provider-setup-guides)
5. [Per-Certificate Provider Override](#per-certificate-provider-override)
6. [Using Wildcard Certificates](#using-wildcard-certificates)
7. [Credential Storage](#credential-storage)
8. [Troubleshooting](#troubleshooting)

---

## What DNS-01 Does

DNS-01 proves you control a domain by creating a DNS TXT record instead of serving files over HTTP:
- Obtain wildcard certificates (`*.example.com`)
- Works when ports 80/443 are not reachable from the Internet
- Works for internal and split-horizon services

Flow:
1. Caddy requests a certificate from the ACME CA (Let's Encrypt, ZeroSSL, or your custom ACME directory).
2. The CA returns a challenge token.
3. Caddy uses your configured DNS provider's API to create `_acme-challenge.<domain>`.
4. The CA verifies the TXT record.
5. The certificate is issued and the TXT record is cleaned up.

---

## Supported Providers

Ingressi supports **24 DNS providers** via its bundled Caddy build (`docker/caddy/go.mod`). Password-type fields are encrypted at rest with AES-256-GCM.

| Provider | Fields | Notes |
| --- | --- | --- |
| **Cloudflare** | `api_token` | `Zone:DNS:Edit` permission |
| **Amazon Route 53** | `access_key_id`, `secret_access_key`, `region`, `hosted_zone_id` | Supports IAM roles when fields are left empty |
| **DigitalOcean** | `auth_token` | Legacy `api_token` entries are migrated automatically |
| **Duck DNS** | `api_token` | Dynamic DNS service |
| **Hetzner** | `api_token` | **Hetzner Cloud API** token (`console.hetzner.com`); old DNS Console tokens no longer work |
| **INWX** | `username`, `password`, `shared_secret` (optional), `endpoint_url` (optional) | Optional 2FA shared secret |
| **Vultr** | `api_token` | |
| **Porkbun** | `api_key`, `api_secret_key` | |
| **PowerDNS** | `server_url`, `api_token`, `server_id` (optional) | Authoritative Server HTTP API; `server_id` defaults to `localhost` |
| **GoDaddy** | `api_token` | Format: `key:secret` |
| **Namecheap** | `api_key`, `user` | |
| **OVH** | `endpoint`, `application_key`, `application_secret`, `consumer_key` | |
| **IONOS** | `auth_api_token` | Format: `prefix.secret` |
| **Linode (Akamai)** | `api_token` | |
| **Njalla** | `api_token` | |
| **Spaceship** | `api_key`, `api_secret` | |
| **deSEC** | `token` | |
| **Bunny** | `access_key` | Bunny DNS API access key |
| **Dynu** | `api_token` | |
| **acme-dns** | `username`, `password`, `subdomain`, `server_url` | Delegated DNS-01 validation only |
| **Infomaniak** | `api_token` | |
| **netcup** | `customer_number`, `api_key`, `api_password` | CCP Webspace API; ships with `600s` delay / `900s` timeout defaults |
| **ClouDNS** | `auth_id` or `sub_auth_id`, `auth_password` | API user or sub-user (API & Resellers) |
| **RFC2136 (BIND / TSIG)** | `key_name`, `key_alg`, `key`, `server` | RFC 2136 dynamic updates via TSIG key |

The provider list is also returned by `GET /api/v1/dns-providers`.

---

## Configuration in Certificate Settings

1. Sign in to Ingressi.
2. Open **Certificates → Certificate settings** (`/certificates/settings`).
3. Scroll to **DNS-01 providers**.
4. Choose a provider, enter its credentials, and click **Save**.
5. If you configure multiple providers, mark one as the **default**.

### Challenge Propagation Settings (optional)

Every provider form accepts two optional Caddy duration fields (`30s`, `10m`, `1h30m`, `2d`, ...):

| Field | Meaning | Default |
| --- | --- | --- |
| **Propagation Delay** | Wait *before* starting propagation checks | None (`600s` for netcup) |
| **Propagation Timeout** | Maximum wait for TXT propagation (`-1` disables the check) | `2m` (`900s` for netcup) |

Custom DNS resolvers for propagation checks are configured on the same page under **DNS resolvers** (`/certificates/settings#dns-resolvers`).

```json
"challenges": {
  "dns": {
    "provider": { "name": "...", "...": "credentials" },
    "propagation_delay": "600s",
    "propagation_timeout": "900s"
  }
}
```

---

## Provider Setup Guides

### Cloudflare
1. Open the [Cloudflare Dashboard](https://dash.cloudflare.com) → **Profile → API Tokens → Create Token**.
2. Use the **Edit zone DNS** template (permission: **Zone → DNS → Edit**).
3. Scope to the relevant zone(s) and copy the token into **API Token**.

### Amazon Route 53
1. Create an IAM user or role with `route53:ChangeResourceRecordSets` and `route53:ListHostedZonesByName`.
2. Enter **Access Key ID**, **Secret Access Key**, **Region**, and optionally **Hosted Zone ID**.
3. For EC2/EKS IAM roles, leave the fields empty.

### DigitalOcean
1. Go to **API → Tokens → Generate New Token** with read and write scopes.
2. Enter the token into **API Token** (stored under the `auth_token` field expected by `caddy-dns/digitalocean`).

### Duck DNS
1. Sign in at [duckdns.org](https://www.duckdns.org/) and copy your token.
2. Paste it into **Token**.

### Hetzner
> **Important:** Hetzner shut down its legacy DNS Console (`dns.hetzner.com`). Tokens from the old console no longer work.

1. Open the [Hetzner Console](https://console.hetzner.com/) and select the project that holds your DNS zone.
2. Go to **Security → API tokens** and create a **Read & Write** token.
3. Paste it into **API Token**.

### INWX
1. Gather your INWX **Username** and **Password**.
2. If your account uses TOTP 2FA, enter the **2FA Shared Secret** (`shared_secret`).
3. Leave **Endpoint URL** blank unless targeting a custom/OTE endpoint.

### Vultr
1. Go to [Vultr Account → API](https://my.vultr.com/settings/#settingsapi).
2. Copy your API Key and paste it into **API Key**.

### Porkbun
1. Go to [Porkbun → API Access](https://porkbun.com/account/api).
2. Enable API access for your domain, generate an API Key and Secret Key, and enter both.

### PowerDNS
1. Enable the HTTP API on your PowerDNS Authoritative Server (`api=yes`, `api-key=...`, `webserver=yes`).
2. Enter **Server URL** (e.g. `https://powerdns.example.net:8081`) and **API Key**.
3. Leave **Server ID** empty unless it differs from `localhost`.

### GoDaddy
1. Create a production API key at the [GoDaddy Developer Portal](https://developer.godaddy.com/keys).
2. Enter it as `API_KEY:API_SECRET`.

### Namecheap
1. Enable API access at [Namecheap API Access](https://ap.www.namecheap.com/settings/tools/apiaccess/) and allowlist your server's IP.
2. Enter **API Key** and **Username**.

### OVH
1. Create API credentials at [OVH API](https://api.ovh.com/createToken/) with `GET/PUT/POST/DELETE /domain/zone/*`.
2. Enter **Endpoint** (e.g. `ovh-eu`), **Application Key**, **Application Secret**, and **Consumer Key**.

### IONOS
1. Create an API token at the [IONOS Developer Portal](https://developer.hosting.ionos.com/).
2. Enter it in `prefix.secret` format.

### Linode (Akamai)
1. Go to [Linode Cloud Manager → API Tokens](https://cloud.linode.com/profile/tokens).
2. Create a Personal Access Token with **Domains: Read/Write**.

### Njalla
1. Generate an API token in your Njalla account settings and enter it into **API Token**.

### Spaceship
1. Open **Launchpad → API Manager** in [Spaceship](https://www.spaceship.com).
2. Generate an API key/secret pair and enter both fields.

### deSEC
1. In [deSEC](https://desec.io/) → **Token Management**, generate a token and paste it into **API Token**.

### Bunny
1. In the Bunny Dashboard, copy your **API Access Key** (account settings).
2. Paste it into **API Access Key** (`access_key`).

### Dynu
1. Open **Control Panel → API Credentials** in [Dynu](https://www.dynu.com/).
2. Create an API token and paste it into **API Token**.

### acme-dns
1. Register an account on your acme-dns server (e.g. `curl -X POST https://auth.acme-dns.io/register`).
2. Add a CNAME from `_acme-challenge.example.com` to the returned `fulldomain`.
3. Enter **Username**, **Password**, **Subdomain**, and **Server URL**.

### Infomaniak
1. Open [Infomaniak Manager](https://manager.infomaniak.com/) → DNS zone → **API settings**.
2. Create a token with domain management scope and enter it into **API Token**.

### netcup
1. Open [netcup CCP](https://www.customercontrolpanel.de) → **Webspace → API** and enable the Webspace API.
2. Enter **Customer Number**, **API Key**, and **API Password**.
3. Default challenge timings are `600s` delay / `900s` timeout due to slow zone replication.

### ClouDNS
1. Open **API & Resellers** in [ClouDNS](https://www.cloudns.net/) and create an API user or sub-user.
2. Enter either **Auth ID** or **Sub-user ID**, plus **API Password**.

### RFC2136 (BIND / TSIG)
1. Generate a TSIG key (e.g. `tsig-keygen -a hmac-sha256 transfer-key`).
2. Grant `allow-update { key "transfer-key"; };` on your zone(s) in `named.conf` and reload BIND.
3. Enter **TSIG Key Name**, **TSIG Algorithm** (e.g. `hmac-sha256`), **TSIG Key Secret** (base64), and **DNS Server** (`host:port`).

---

## Per-Certificate Provider Override

When different domains live at different DNS providers:

- **Certificates page:** Open **Certificates → New managed certificate** (or **Edit** on an existing managed certificate) and choose a specific **DNS provider** instead of the default.
- **Proxy host page:** On the host's **Certificate** tab, check **Obtained with** and use **Use a different DNS provider** to create a managed certificate for that host with the chosen provider.

Each certificate uses the propagation delay and timeout of its own provider. Choosing the default again clears the override. Note: a managed certificate with auto-renew used by a proxy host covers **all** domains configured on that certificate (including wildcards).

---

## Using Wildcard Certificates

1. Create a proxy host (or managed certificate) with domain `*.example.com`.
2. DNS-01 must be configured (HTTP-01 cannot issue wildcard certificates).
3. Note that `*.example.com` covers `app.example.com` and `api.example.com`, **not** the apex `example.com` or nested subdomains (`a.b.example.com`). Add `example.com` explicitly if you need both.

---

## Credential Storage

Password-type credential fields are encrypted at rest with AES-256-GCM using a key derived from `SESSION_SECRET`. `GET /api/v1/settings/dns-provider` returns only `configuredFields`, never the values.

- When rotating `SESSION_SECRET`, keep the old value in `SESSION_SECRET_PREVIOUS` so credentials re-encrypt automatically on startup.
- With instance sync, the master seals DNS provider credentials to each replica's pinned sync key (`documentation/instance-sync.md`).
- Legacy `cloudflare` settings are automatically migrated into the multi-provider format and encrypted.

---

## Troubleshooting

- **Issuance error details:** Ingressi displays Caddy's last sanitized error directly on the **Certificates** page, the host's **Overview** tab, and under **Needs attention** (read from `tls-issuance.log` in the `caddy-logs` volume).
- **TXT record not found / timeout:** Verify credentials and increase **Propagation Delay** / **Propagation Timeout** for slow providers (e.g. netcup, ClouDNS). Check propagation with `dig _acme-challenge.example.com TXT`.
- **Hetzner fails with auth error:** Ensure you are using a Hetzner Cloud API token from `console.hetzner.com`, not a legacy `dns.hetzner.com` token.
- **Caddy logs:** `docker compose logs caddy | grep -i dns`

---

## Related Documentation

- [Certificates (canonical docs)](https://github.com/ingres-si/ingressi/blob/develop/documentation/certificates.md)
- [[Certificate Management]] · [[Cloudflare DNS Configuration]] · [[Troubleshooting]]
