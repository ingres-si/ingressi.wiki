# Feature Guide: Instance Sync

> **Canonical references:**
> - **[documentation/instance-sync.md](https://github.com/ingres-si/ingressi/blob/develop/documentation/instance-sync.md)** — push sync, sealed secrets, sync key pinning
> - **[ee/docs/fleet.md](https://github.com/ingres-si/ingressi/blob/develop/ee/docs/fleet.md)** — pull replicas, environments, promotions, canary rollouts, drift detection
> - **[ee/docs/high-availability.md](https://github.com/ingres-si/ingressi/blob/develop/ee/docs/high-availability.md)** — shared certificate storage, Litestream SQLite cluster, PostgreSQL replicas

## Key Capabilities

- Syncs proxy hosts, L4 proxy hosts, certificates, CA/client certificates, access lists, Variables & Secrets, and settings from a master to replicas.
- **Sealed secrets:** Master fetches each replica's sync public key (`GET /api/instances/sync`) and seals secrets with X25519 + HKDF-SHA256 + AES-256-GCM so master and replicas do not share `SESSION_SECRET`.
- **Sync key pinning:** Trust on first use (or manual / `INSTANCE_SLAVES` pinning) with automatic re-pinning when a rotated replica sends a `SESSION_SECRET_PREVIOUS` proof.
- **CA private keys stay on the master**; replicas validate client certificates but cannot issue from master CAs.
- User accounts, groups, and alert rules are not synced.

## Related Documentation

- [Instance sync (canonical docs)](https://github.com/ingres-si/ingressi/blob/develop/documentation/instance-sync.md)
- [[Troubleshooting]] · [[Environment Variables Reference]]
