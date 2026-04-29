# Development Guide

## Prerequisites

- Docker Engine 20.10+ and Docker Compose v2+
- Python 3.11+ with [uv](https://github.com/astral-sh/uv) (for local backend development)
- Node.js 18+ (for local frontend development)

## Running the full stack

```bash
make dev     # docker compose up --build (foreground with logs)
```

The app will be available at http://localhost:3000.

## Make commands

| Command | Description |
|---------|-------------|
| `make dev` | Build and run in foreground |
| `make build` | Build containers only |
| `make down` | Stop all services |
| `make pull` | Pull pre-built release images |
| `make test` | Run backend tests in Docker (SQLite, no MySQL needed) |
| `make seed` | Run seed script to load sample data |
| `make lint` | Run ruff linter on backend code |
| `make hooks-install` | Install local pre-commit and pre-push hooks |
| `make secrets-scan` | Scan the full git history for secrets with gitleaks |
| `make verify` | Run lint, tests, frontend build, and secret scan |

## Testing

```bash
make test
```

Tests run inside a Docker container using an in-memory SQLite database, so no running MySQL instance is required.

Test coverage includes:

- Authentication flows (login, logout, token refresh)
- Role enforcement (admin vs readonly)
- CRUD operations on all resource types
- Automation API flows (Git repos, job templates, automation runs, vault credentials)
- Monitoring API flows
- AI Ops API flows (providers, agents, tools, conversations, and chat safeguards)
- Proxmox credential handling and encryption
- Sync scheduling
- Pending host queue (promote, dismiss)
- Field encryption

## Linting

```bash
make lint
```

Uses [ruff](https://github.com/astral-sh/ruff) for Python linting.

## Seeding sample data

```bash
make seed
```

Runs `backend/seed.py` with `uv` to populate the database with sample environments, host types, VLANs, roles, and hosts.

## Database migrations

SLIM uses Alembic for database migrations. Migrations run automatically on backend startup.

The first public release is revision `001`. Fresh Docker installs load the complete schema from `db/schema.sql`, which also stamps `alembic_version` to `001`.

For public releases after `001`, add incremental Alembic migrations in `backend/alembic/versions/` and keep `db/schema.sql` aligned for fresh installs. Do not add pre-release squash migrations back into the public history.

## Automation development notes

Automation features span multiple parts of the stack:

- backend API and database models
- Git repo sync and playbook discovery services
- job template scheduling
- the `ansible-runner` sidecar container
- frontend pages under the Automation section

AI Ops spans the backend AI router/service layer plus the shared `AssistantPanel` frontend component and the `/assistant` route.

When changing automation behavior, review both the backend service layer and the sidecar implementation.

## API docs

Set `LOG_LEVEL=DEBUG` in `.env` to enable Swagger UI at http://localhost:3000/api/docs. This is useful during development but should be disabled in production.
