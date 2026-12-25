# Feature Guide: Analytics

> **Canonical references:**
> - **[documentation/analytics.md](https://github.com/ingres-si/ingressi/blob/develop/documentation/analytics.md)** — ClickHouse traffic analytics, filtering, retention, outcomes
> - **[documentation/security-events.md](https://github.com/ingres-si/ingressi/blob/develop/documentation/security-events.md)** — WAF, geo, access list, sign-in, and rate-limit blocks
> - **[documentation/charts.md](https://github.com/ingres-si/ingressi/blob/develop/documentation/charts.md)** — reading the charts
> - **[ee/docs/analytics-questions.md](https://github.com/ingres-si/ingressi/blob/develop/ee/docs/analytics-questions.md)** · **[ee/docs/ai-analyst.md](https://github.com/ingres-si/ingressi/blob/develop/ee/docs/ai-analyst.md)** — plain-language questions and AI analyst

## Key Capabilities

- **Full unsampled storage in ClickHouse** (enabled by default via `COMPOSE_PROFILES=clickhouse`, 30-day default retention via `CLICKHOUSE_RETENTION_DAYS`).
- **Exact WAF correlation:** Analytics matches WAF blocks to access-log lines using Coraza's transaction ID.
- **UTC timestamp contract:** Events are stored as Unix timestamps so ClickHouse timezone changes never shift charts.
- **Flexible filtering:** Substring `contains` / `not_contains` filters, saved views, request log folding, and CSV export.
- **AI analyst:** Ask plain-language questions about traffic using Anthropic or any OpenAI-compatible server (such as Ollama).

## Related Documentation

- [Traffic analytics (canonical docs)](https://github.com/ingres-si/ingressi/blob/develop/documentation/analytics.md)
- [[Installation Guide]] · [[Feature Guide WAF]]
