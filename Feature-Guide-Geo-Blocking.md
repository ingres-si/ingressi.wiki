# Feature Guide: Geo Blocking

> **Canonical reference:** This page is a summary. Full documentation lives in [documentation/geo-blocking.md](https://github.com/ingres-si/ingressi/blob/develop/documentation/geo-blocking.md).

## Key Capabilities

- Block or allow traffic globally and per host by **country, continent, AS number, CIDR range, or IP address**.
- Powered by MaxMind GeoLite2 databases (updated every 72 hours via the `geoipupdate` profile / `ingressi-geoipupdate` container).
- Allow rules win over block rules; turning off global geo rules no longer affects hosts with their own rules in merge mode.
- Works with **Host defaults → Trusted proxies** (including **Use these ranges for geo blocking too**) and **PROXY protocol from** on ports 80/443.
- Supports custom status codes/bodies or 302 redirects on blocked requests.

## Related Documentation

- [Geo blocking (canonical docs)](https://github.com/ingres-si/ingressi/blob/develop/documentation/geo-blocking.md)
- [[Feature Guide Access Lists]] · [[Installation Guide]]
