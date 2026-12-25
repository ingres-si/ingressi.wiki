# Feature Guide: Access Lists

> **Canonical reference:** This page is a summary. Full documentation lives in [documentation/access-lists.md](https://github.com/ingres-si/ingressi/blob/develop/documentation/access-lists.md).

## Key Capabilities

- **Ordered allow/deny rules:** Match client IP addresses, CIDR ranges, countries, continents, or AS numbers (MaxMind GeoLite2).
- **HTTP Basic Auth:** Multi-account password lists, with an option to **skip Basic Auth for allowed addresses** (`skipAuthForAllowed`).
- **Path-scoped access lists:** Apply an access list to specific paths of a host (`pathAccessLists`, **Access → Access lists for paths**).
- **Global blocked sources:** Block abusive IPs, CIDRs, or ASNs across every host, with optional expiring entries.
- **Permissions:** Changing a host's access list requires `access_lists:write`.

## Related Documentation

- [Access lists (canonical docs)](https://github.com/ingres-si/ingressi/blob/develop/documentation/access-lists.md)
- [[Feature Guide Geo Blocking]] · [[Feature Guide Forward Auth]] · [[Feature Guide WAF]]
