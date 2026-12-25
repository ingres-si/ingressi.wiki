# Contributing & Development

Local development, testing, database migrations, and pull request workflow for **Ingressi**.

## Repository & Licensing

- **Repository:** [ingres-si/ingressi](https://github.com/ingres-si/ingressi)
- **Target branch for PRs:** `develop`
- **Licensing:** Code under `ee/` is licensed under the **Elastic License 2.0**; everything else (including thin Next.js route re-exports under `app/`) is **MIT**. See [`ee/README.md`](https://github.com/ingres-si/ingressi/blob/develop/ee/README.md).

## Prerequisites

- **Bun** (primary runtime and package manager; see `package.json` / `bun.lock`)
- **Docker** (for Caddy, ClickHouse, and optional PostgreSQL 19)
- **Git**

## Local Setup

```bash
git clone https://github.com/YOUR-USERNAME/ingressi.git
cd ingressi
git remote add upstream https://github.com/ingres-si/ingressi.git

bun install
cp .env.example .env
```

Configure `.env` for local development (use generated values — never commit `.env`):

```env
NODE_ENV=development
SESSION_SECRET=<32+-character-random-secret>
ADMIN_USERNAME=admin
ADMIN_PASSWORD=<strong-password-meeting-policy>
CADDY_API_URL=http://localhost:2019
DATABASE_URL=file:./data/ingressi.db
BASE_URL=http://localhost:3000
```

Start Caddy (and ClickHouse if needed) and run the dev server:

```bash
docker compose up -d caddy
bun run dev
```

## Database & Dual-Dialect Schema (SQLite + PostgreSQL)

Ingressi supports both SQLite (`drizzle/`) and PostgreSQL 16+ (`drizzle-pg/`, tested on PostgreSQL 19).

- **Generate SQLite migration:** `bun run db:generate`
- **Apply migrations:** `bun run db:migrate`
- **Regenerate PostgreSQL schema:** `bun run db:generate-pg-schema`
- **Check PostgreSQL schema parity:** `bun run db:check-pg-schema`
- **Copy SQLite → PostgreSQL:** `bun run db:copy-to-postgres`

Read [`src/lib/db/README.md`](https://github.com/ingres-si/ingressi/blob/develop/src/lib/db/README.md) before changing schema or queries — every database test runs against **both** SQLite and PostgreSQL.

## Testing & Verification

| Command | What it runs |
| --- | --- |
| `bun run test:all` | Typecheck, lint, PostgreSQL schema check, and unit/integration tests on SQLite + PostgreSQL (`TEST_DATABASE_URL`) |
| `bun run typecheck` | `tsc --noEmit && tsc6 --noEmit` |
| `bun run lint` | ESLint across the repository |
| `bun run test` | Vitest unit & integration suite (SQLite) |
| `bun run test:pg` | Vitest suite on PostgreSQL |
| `bun run test:e2e` | Playwright E2E suite on Docker Compose |
| `bun run test:e2e:pg` | Playwright E2E suite on PostgreSQL |
| `bun run screenshots:site` | Capture synthetic dashboard screenshots for the website and README |

## Documentation & Pull Requests

- Keep user-facing docs updated in `documentation/` (core) or `ee/docs/` (`ee/` modules).
- Open pull requests against **`develop`**, following existing TypeScript/Prettier conventions and adding tests for new behaviour.
- Bugs and feature requests: [GitHub Issues](https://github.com/ingres-si/ingressi/issues).
- Questions and ideas: [GitHub Discussions](https://github.com/ingres-si/ingressi/discussions).
- Security vulnerabilities: **do not** open a public issue — use [private vulnerability reporting](https://github.com/ingres-si/ingressi/security/advisories/new) (`SECURITY.md`).
