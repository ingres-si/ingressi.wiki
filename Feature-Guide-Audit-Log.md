# Feature Guide: Audit Log

> **Canonical references:**
> - **[documentation/audit-log.md](https://github.com/ingres-si/ingressi/blob/develop/documentation/audit-log.md)** — dashboard audit log, filters, and before/after diffs
> - **[ee/docs/audit-streaming.md](https://github.com/ingres-si/ingressi/blob/develop/ee/docs/audit-streaming.md)** — hash-chain verification, SIEM streaming (syslog, webhook, Splunk HEC), export, and retention

## Key Capabilities

- Records every configuration change, sign-in, security action, and administrative event with actor, timestamp, and before/after diff.
- Entries are linked into a **tamper-evident hash chain** verifiable on demand from the dashboard or `GET /api/v1/audit-log/verify`.
- Supports streaming to external SIEM targets, export, and configurable retention.

## Related Documentation

- [Audit log (canonical docs)](https://github.com/ingres-si/ingressi/blob/develop/documentation/audit-log.md)
- [Audit streaming (canonical docs)](https://github.com/ingres-si/ingressi/blob/develop/ee/docs/audit-streaming.md)
