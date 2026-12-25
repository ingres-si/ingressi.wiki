# Feature Guide: WAF (Web Application Firewall)

> **Canonical references:**
> - **[documentation/waf.md](https://github.com/ingres-si/ingressi/blob/develop/documentation/waf.md)** — Coraza, OWASP CRS 4.30, paranoia levels, exclusions, custom SecLang rules
> - **[documentation/security-events.md](https://github.com/ingres-si/ingressi/blob/develop/documentation/security-events.md)** — inspecting matches, explaining peaks, tuning suggestions

## Key Capabilities

- **Coraza + OWASP Core Rule Set 4.30**, off until enabled globally or per host (`Off`, `Detection only`, `Blocking`).
- **Paranoia levels 1–4** with optional level N+1 detection-only logging, configurable inbound/outbound anomaly thresholds, and log-only mode.
- **WebSocket inspection:** As of v2.13.0, the WAF inspects WebSocket upgrade requests like any other request (the old **WebSockets** toggle was removed).
- **Binary body handling:** Non-form/multipart/JSON/XML bodies (protobuf, gRPC, octet-stream) are inspected as raw values rather than form-parsed.
- **Scoped rule exclusions:** Manage exclusions in place on each host's **Security** tab or in bulk from **Security events**, scoped to host, path (decoded/normalized), and/or variable.
- **Custom SecLang rules:** `phase:1` `allow` rules run before the CRS; other custom rules run after. Unsafe file-read/program/engine-toggle directives and duplicate IDs are automatically dropped and reported.
- **Credential redaction:** Authorization headers, cookies, tokens, and credential query/form parameters are stored as `[redacted]` in event logs.
- **Fail2Ban/SIEM logs:** Read `waf-audit.log` (JSON, includes `Host`, URI, client IP, and rule IDs); Coraza's `waf-rules.log` always has an empty `[hostname ""]`.

## Related Documentation

- [WAF (canonical docs)](https://github.com/ingres-si/ingressi/blob/develop/documentation/waf.md)
- [Security events (canonical docs)](https://github.com/ingres-si/ingressi/blob/develop/documentation/security-events.md)
- [[Troubleshooting]]
