# Environment Variables Reference

> **Canonical reference:** The full, up-to-date environment variable reference is maintained directly in the main repository:
> - **[documentation/configuration.md](https://github.com/ingres-si/ingressi/blob/develop/documentation/configuration.md)** — core web, auth, rate-limit, instance sync, and ClickHouse variables
> - **[documentation/postgresql.md](https://github.com/ingres-si/ingressi/blob/develop/documentation/postgresql.md)** — `DATABASE_URL`, `DATABASE_SSL_CA_FILE`, `DATABASE_POOL_MAX`, `DATABASE_DIALECT`
> - **[ee/docs/high-availability.md](https://github.com/ingres-si/ingressi/blob/develop/ee/docs/high-availability.md)** — `HA_*`, `DASHBOARD_UPSTREAMS`, Redis/Valkey shared state
> - **[ee/docs/fleet.md](https://github.com/ingres-si/ingressi/blob/develop/ee/docs/fleet.md)** — `INSTANCE_SYNC_MODE=pull`, `INSTANCE_MASTER_URL`, `INSTANCE_PULL_*`

## Essential Reminders

- `.env.example` leaves `SESSION_SECRET`, `ADMIN_PASSWORD`, and `CLICKHOUSE_PASSWORD` empty — fill them in before running `docker compose up -d`.
- Always apply `.env` changes with `docker compose up -d --force-recreate web` (`docker compose restart` does **not** re-read `.env`).
- Set `BASE_URL` to your public HTTPS dashboard URL for OAuth, 2FA/passkeys, and forward auth.
- Rotate `SESSION_SECRET` using `SESSION_SECRET_PREVIOUS` so stored secrets re-encrypt automatically on startup.
- Only variables forwarded in `docker-compose.yml` under `services.web.environment` take effect inside the container.
- Give numeric variables their documented defaults rather than empty strings (an empty value is read as `0`).

## Related Documentation

- [[Installation Guide]] · [[Security Configuration]] · [[Troubleshooting]]
