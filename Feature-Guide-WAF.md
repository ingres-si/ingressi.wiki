# Feature Guide: WAF

Web Application Firewall powered by [Coraza](https://coraza.io/) with optional [OWASP Core Rule Set](https://coreruleset.org/).

## Table of Contents

1. [Overview](#overview)
2. [Enable the WAF](#enable-the-waf)
3. [Per-Host Configuration](#per-host-configuration)
4. [WAF Events](#waf-events)
5. [Rule Suppression](#rule-suppression)
6. [Request Body Limits](#request-body-limits)
7. [Custom Directives](#custom-directives)
8. [CRS Anomaly Scoring](#crs-anomaly-scoring-why-a-rule-can-log-critical-but-not-block)
9. [Troubleshooting](#troubleshooting)

---

## Overview

The WAF inspects incoming HTTP requests and applies rule-based detection. When a request matches a rule it is either:

- **Blocked** — the request is rejected with HTTP 403
- **Detected** — the request is logged but allowed through

Events are recorded per request and visible in **WAF → Events**.

---

## Enable the WAF

1. Open **WAF** in the sidebar.
2. Click the **Settings** tab.
3. Toggle **Enable WAF globally (blocking)**.
4. Optionally check **Load OWASP Core Rule Set** (recommended — covers SQLi, XSS, LFI, RCE, and more).
5. Click **Save WAF settings**.

Configuration takes effect immediately on the next request.

---

## Per-Host Configuration

Each proxy host can override the global WAF setting:

- **Disabled** — WAF off for this host, regardless of global state
- **Global** (default) — inherit global WAF settings
- **Custom** — enable/disable, OWASP CRS, custom directives, and rule suppressions specific to this host

Hosts using **Custom** mode merge their settings with (or completely override) the global config.

To configure:
1. Open the proxy host dialog (edit an existing host or create a new one).
2. Scroll to the **WAF** section.
3. Select the desired mode and fill in any custom settings.

---

## WAF Events

The **Events** tab shows a searchable, paginated log of all WAF activity.

### Period filters

Time range filters above the table let you scope which events are shown:

| Filter | Window |
|--------|--------|
| All | All stored events (default) |
| 24h | Last 24 hours |
| 7d | Last 7 days |
| 30d | Last 30 days |
| Custom | Date/time pickers for start and end |

### Stats bar

Above the table, a stats bar shows totals for the selected period — total events, blocked count, detected count, and unique client IPs.

### Columns

| Column | Description |
|--------|-------------|
| Time | When the request arrived |
| Action | Blocked or Detected |
| Severity | CRITICAL, ERROR, HIGH, WARNING, NOTICE, INFO |
| Host | The proxy host that handled the request |
| Client IP | Source IP address, with country code if GeoIP is configured |
| M | HTTP method |
| URI | Request path |
| Rule ID | OWASP CRS or custom rule that matched |
| Rule Message | Human-readable rule description |

### Event Detail

Click any row to open an **inline detail panel** below the table (not a modal or drawer). The panel stays visible while you browse the table, and scrolls into view automatically when a row is clicked.

The panel has four tabs:

| Tab | Contents |
|-----|----------|
| **Summary** | Rule ID, severity, action, host, client IP, method, URI. Quick-suppress buttons (globally or per host) are here. |
| **Request** | Full HTTP request details — method, protocol, URI, headers, and body if present |
| **Response** | Response status, protocol, and headers |
| **Raw Audit** | Raw Coraza audit JSON, pretty-printed and scrollable |

### Search

Search filters by host, client IP, URI, or rule message. Results are paginated server-side.

---

## Rule Suppression

Suppressing a rule removes it from the WAF for all matching requests. Use this to fix false positives.

### Global suppression

Suppressed rules apply to **all hosts using global WAF settings**. Rules suppressed globally use `SecRuleRemoveById` under the hood.

- From an event: open the detail drawer → click **Suppress Globally**
- From the tab: **WAF → Suppressed Rules** → enter a rule ID and click **Look up** → **Suppress Globally**

### Per-host suppression

Suppressed rules apply only to the specific host where the event triggered.

- From an event: open the detail drawer → click **Suppress for {host}**

Per-host suppressions are stored in the host's custom WAF config.

### Remove a suppression

Open **WAF → Suppressed Rules** and click the delete icon next to the rule.

---

## Request Body Limits

Coraza buffers each request body so rules can inspect it, and rejects anything
larger than its limit. With the OWASP CRS loaded that limit is **12.5 MiB** —
which is why large uploads (Nextcloud chunks, Immich assets, object storage
PUTs) start failing with `413` as soon as the WAF is enabled, while the same
host works fine with it off.

Three fields cover it, in **WAF → Settings** globally and in the WAF section of
each proxy host:

| Field | SecLang directive | Notes |
| --- | --- | --- |
| Max body size | `SecRequestBodyLimit` | Buffered per request. Coraza's hard maximum is **1024 MiB (1 GiB)** |
| Buffered in memory | `SecRequestBodyInMemoryLimit` | Anything beyond this spills to disk. Must not exceed the max body size |
| Over-limit action | `SecRequestBodyLimitAction` | `Reject` returns 413; `Process partial` inspects the buffered part and forwards the rest |

Both sizes are entered in MiB. Leave a field blank to inherit — the global
setting for a host, or Coraza's own default when nothing is set.

**Sizing:** the limit applies to a single request body, not the whole upload.
Clients that chunk their uploads (Nextcloud, Immich) only need a limit above
one chunk. `Process partial` is the safer choice for hosts serving very large
files: rules still see the leading bytes and nothing is dropped.

> Values above 1 GiB are refused when you save. Coraza validates its limits
> while Caddy loads the config, so an out-of-range value would make Caddy
> reject the whole configuration and *every* host would stop picking up
> changes — not just the one being edited.

`SecRequestBodyNoFilesLimit` is accepted in custom directives for
compatibility, but Coraza parses and ignores it
([corazawaf/coraza#896](https://github.com/corazawaf/coraza/issues/896)) — it
has no effect on uploads.

---

## Custom Directives

Advanced users can write raw ModSecurity SecLang directives in the **Custom SecLang Directives** field (WAF Settings tab, or per-host config).

Directives are applied **after** the OWASP CRS when both are enabled.

### Common patterns

**Allow an IP unconditionally:**
```
SecRule REMOTE_ADDR "@ipMatch 1.2.3.4" "id:9000,phase:1,allow,nolog,msg:'Allow IP'"
```

**Disable WAF for a path:**
```
SecRule REQUEST_URI "@beginsWith /api/" "id:9001,phase:1,ctl:ruleEngine=Off,nolog"
```

**Remove all XSS rules:**
```
SecRuleRemoveByTag "attack-xss"
```

**Block a specific User-Agent:**
```
SecRule REQUEST_HEADERS:User-Agent "@contains badbot" "id:9002,phase:1,deny,status:403,log"
```

**Block access to sensitive files (`.env`, `.git`, `wp-config.php`, etc.):**
```
SecRule REQUEST_URI "@rx (?i)(?:^|/)(?:\.env|\.git|\.htaccess|\.htpasswd|\.bash_history|wp-config\.php|id_rsa|etc/passwd|etc/shadow)(?:/|$|[?#])" "id:9003,phase:1,deny,status:403,msg:'Blocked Restricted File',log"
```
This uses an anchored regex so it only blocks the exact files. Do not wrap the
argument in square brackets and do not use `@pm` here: `@pm` matches
case-insensitive **substrings**, so `.env` also blocks innocent paths like
`/docs/.envelope`, and wrapping it in `[...]` makes Coraza fail to compile the
rule.

Quick Templates are available in the UI (click **Quick Templates** in the Settings tab).

---

## CRS Anomaly Scoring: Why a Rule Can Log CRITICAL but Not Block

OWASP CRS rules generally carry the `block` action, but the CRS runs in
**anomaly scoring mode** by default. This means `block` does not reject the
request on its own: the rule matches, sets an anomaly-score increment, and an
_end-of-request_ rule (949110 / 949111) only denies when the cumulative
inbound anomaly score crosses a threshold (default **5**). A rule marked
`severity: CRITICAL` contributes the most points, but a single hit below the
threshold still passes.

That is why a rule such as **930130 (Restricted File Access Attempt)** can
appear in **WAF → Events** as `CRITICAL` while the request still goes through.
It is expected CRS behaviour, not a CPM bug and not an ordering problem.

To force a specific CRS rule to hard-block regardless of the threshold, add a
custom directive with an explicit `deny,status:403` action instead of relying
on the rule's `block`. A self-contained rule that does not depend on the CRS
set looks like this:

```
SecRule REQUEST_URI "@rx (?i)(?:^|/)(?:\.env|\.git|\.htaccess|\.htpasswd|\.bash_history|wp-config\.php|id_rsa|etc/passwd|etc/shadow)(?:/|$|[?#])" "id:9003,phase:1,deny,status:403,msg:'Blocked Restricted File',log"
```

The standalone `deny` bypasses the anomaly threshold. Make sure the host WAF
engine **Mode** is `On` (not `DetectionOnly`): `DetectionOnly` swallows even an
explicit `deny` and only logs.

> Coraza refuses to compile a rule it cannot parse, so a malformed custom
> directive makes Caddy reject the *entire* config and every host stops picking
> up changes. CPM warns about directives it would drop (see the inline message
> at save time), but it cannot validate SecLang syntax, so always test a new
> rule before relying on it.

---

## Troubleshooting

### Large uploads fail with 413

The WAF's request body limit is almost always the cause. Raise **Max body
size** under **Request Body Limits** (globally, or on the affected host), or
switch the over-limit action to **Process partial**. See
[Request Body Limits](#request-body-limits).

### A rule logs CRITICAL but the request still goes through

This is usually CRS **anomaly scoring**, not a misconfiguration: a single rule
match below the inbound anomaly threshold (default 5) only logs. See
[CRS Anomaly Scoring](#crs-anomaly-scoring-why-a-rule-can-log-critical-but-not-block).
To hard-block a specific rule, add a standalone `deny,status:403` rule as
shown there, and confirm the WAF engine **Mode** is `On` rather than
`DetectionOnly`.

### Requests blocked that shouldn't be

1. Check the event in **WAF → Events** and note the Rule ID.
2. Use **Suppress Globally** or **Suppress for host** from the event drawer.
3. If many rules are firing for legitimate traffic, consider disabling the OWASP CRS and enabling only specific rule categories via custom directives.

### No events appearing

Checks:
1. Verify WAF is enabled (**WAF → Settings** toggle is on).
2. Confirm traffic is reaching the proxy host (check Caddy access logs).
3. If the WAF was enabled after creating a proxy host, verify the host configuration was re-applied (edit the host and save).

### WebSocket connections failing

The WAF is WAF-aware for WebSocket upgrade requests. If WebSocket connections fail after enabling the WAF, check the WAF events for blocked upgrade requests and suppress the relevant rules.

---

## Related Documentation

- [[Feature Guide Proxy Hosts]]
- [[Feature Guide Geo Blocking]]
- [[Environment Variables Reference]]
- [[Troubleshooting]]

---

**Need help?** [Open an issue](https://github.com/fuomag9/caddy-proxy-manager/issues) with the rule IDs, request details (no sensitive data), and relevant logs.
