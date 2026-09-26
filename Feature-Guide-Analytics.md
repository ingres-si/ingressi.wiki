# Feature Guide: Analytics

View traffic metrics, geographic distribution, and blocked request details for your proxy hosts.

## Table of Contents

1. [Overview](#overview)
2. [Traffic Timeline](#traffic-timeline)
3. [Geographic Map](#geographic-map)
4. [Protocol Breakdown](#protocol-breakdown)
5. [User Agents](#user-agents)
6. [Blocked Requests](#blocked-requests)
7. [Filtering](#filtering)

---

## Overview

The Analytics page (`/analytics`) provides a real-time view of traffic flowing through your proxy hosts. Data is parsed from Caddy's structured access logs and stored in ClickHouse, a columnar database optimised for fast aggregation over millions of rows. Data is automatically retained for 30 days by default via ClickHouse TTL.

Key metrics displayed at the top:
- **Total requests** in the selected time range
- **Unique client IPs**
- **Blocked request percentage** (geo blocking + WAF)
- **Bytes served**

---

## Traffic Timeline

An interactive time-series chart showing request volume over the selected period. The chart splits traffic into allowed and blocked requests so you can spot anomalies.

### Time ranges

Select from preset ranges or define a custom window:

| Preset | Window |
|--------|--------|
| 1h | Last hour |
| 12h | Last 12 hours |
| 24h | Last 24 hours |
| 7d | Last 7 days |
| 30d | Last 30 days |
| Custom | Pick start and end date/time |

---

## Geographic Map

An interactive world map showing request volume by country. Countries are colour-coded by traffic density. Click a country to see its request count and breakdown.

Requires MaxMind GeoLite2 databases. See [[Feature Guide Geo Blocking]] for GeoIP setup.

---

## Protocol Breakdown

Pie chart showing HTTP vs HTTPS request distribution with percentages.

---

## User Agents

Parsed user agent statistics showing the most common browsers, crawlers, and tools:

- **Browsers:** Chrome, Firefox, Safari, Edge, Opera, etc.
- **Crawlers:** Googlebot, Bingbot, etc.
- **Tools:** curl, Python requests, wget, etc.

Unrecognised user agents are shown as their first 32 characters.

### Chart labels

User-agent and protocol labels come from request data that any client can set. Since the release after v1.12.0, characters other than letters, digits, spaces and `. _ - / ( ) + : ; , @ [ ] =` are shown as `?` in these charts' labels, legends and tooltips, so a crafted `User-Agent` cannot inject HTML into the page.

---

## Blocked Requests

A paginated table of blocked requests showing:
- Timestamp
- Client IP and country
- Requested host and URI
- Block reason (geo blocking or WAF rule)

This combines data from both the geo blocker and the WAF.

---

## Filtering

### Multi-host filtering

Select one or more proxy hosts to scope the analytics view. By default, all hosts are included.

### Time range

All charts and tables update when you change the time range. The selected range is preserved in the URL for bookmarking.

---

## Architecture

Analytics uses a dedicated ClickHouse container for storage. The log parser reads Caddy's access logs every 30 seconds and inserts events into ClickHouse. All analytics API queries run against ClickHouse, keeping the main SQLite database free for application config and auth.

| Component | Storage |
|-----------|---------|
| Traffic events | ClickHouse (`traffic_events`) |
| WAF events | ClickHouse (`waf_events`) |
| Log parser state (file offsets) | SQLite |
| App config, users, proxy hosts | SQLite |

**Data retention:** 30 days by default, enforced automatically by ClickHouse TTL. Change it with `CLICKHOUSE_RETENTION_DAYS`; on the next startup the existing tables' TTL is migrated to the new value. No manual cleanup needed.

**Configuration:** Set `CLICKHOUSE_PASSWORD` in your `.env` file. See [[Environment Variables Reference#ClickHouse Analytics]] for all options.

---

## Enabling and Disabling ClickHouse

ClickHouse is **optional** and controlled via the `clickhouse` Docker Compose profile. It is **enabled by default** in `.env.example`.

Since the release after v1.12.0, `.env.example` leaves `CLICKHOUSE_PASSWORD` empty, and `docker compose up` stops with `ERROR - CLICKHOUSE_PASSWORD is required` until you set it (or remove `clickhouse` from `COMPOSE_PROFILES`).

### To enable analytics

Add to your `.env`:

```env
COMPOSE_PROFILES=clickhouse
CLICKHOUSE_PASSWORD=your-clickhouse-password   # openssl rand -base64 32
```

Then start (or restart) the stack:

```bash
docker compose up -d
```

### To disable analytics

Remove `clickhouse` from `COMPOSE_PROFILES` (or leave the variable unset). The web container starts normally without ClickHouse. The Analytics page will show a banner explaining that ClickHouse is not enabled and how to enable it.

When analytics is disabled, the logging-disabled banner on the Proxy Hosts page is also suppressed — there is no point warning about logging if there is nowhere to store the data.

### Combining profiles

To enable both analytics and automatic GeoIP updates:

```env
COMPOSE_PROFILES=clickhouse,geoipupdate
CLICKHOUSE_PASSWORD=your-clickhouse-password
GEOIPUPDATE_ACCOUNT_ID=your-account-id
GEOIPUPDATE_LICENSE_KEY=your-license-key
```

---

## Related Documentation

- [[Feature Guide WAF]]
- [[Feature Guide Geo Blocking]]
- [[Feature Guide Proxy Hosts]]
- [[Environment Variables Reference]]

---

**Need help?** [Open an issue](https://github.com/fuomag9/caddy-proxy-manager/issues) with details about what you expected to see.
