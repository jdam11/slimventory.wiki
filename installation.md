# Installation

SLIM runs as a Docker Compose stack with four services: MySQL 8, a FastAPI backend, an Nginx-served React frontend, and an Ansible runner sidecar.

For a full first-time walkthrough, start with [Setup Guide](setup-overview).

## Requirements

- Docker Engine 20.10+
- Docker Compose v2+
- At least 1 GB of free RAM

## Option A — Pre-built images (recommended)

Use the pre-built images from Docker Hub. No local build toolchain required.

### 1. Clone the repository

```bash
git clone https://github.com/jdam11/slimventory slim
cd slim
```

### 2. Create your environment file

```bash
cp .env.example .env
```

Edit `.env` and set the required values:

```env
# Generate with: python -c "import secrets; print(secrets.token_hex(32))"
SECRET_KEY=<your-random-64-hex-chars>

DB_PASSWORD=<strong-database-password>
MYSQL_ROOT_PASSWORD=<strong-root-password>

ADMIN_PASSWORD=<strong-admin-password>
READONLY_PASSWORD=<strong-readonly-password>
```

See [Configuration](configuration) for the full list of environment variables.

### 3. Pull and start

```bash
docker compose -f docker-compose.release.yml pull
docker compose -f docker-compose.release.yml up -d
```

Or use the Makefile shortcut:

```bash
make pull
docker compose -f docker-compose.release.yml up -d
```

## Option B — Build from source

Build all images locally from the repository.

### 1. Clone the repository

```bash
git clone https://github.com/jdam11/slimventory slim
cd slim
```

### 2. Create your environment file

Same as Option A step 2 above.

### 3. Build and start

```bash
docker compose up --build -d
```

Or use the Makefile:

```bash
make dev    # foreground with logs
make build  # build only
```

## Accessing the application

| Service | URL |
|---------|-----|
| Web UI | http://localhost:3000 |
| API health check | http://localhost:3000/api/health |
| API docs (debug mode only) | http://localhost:3000/api/docs |

> API docs (Swagger UI) are only available when `LOG_LEVEL=DEBUG`. This is disabled by default for security.

## Logging in

Use the admin credentials configured in `.env`:

- **Username:** value of `ADMIN_USERNAME` (default: `admin`)
- **Password:** value of `ADMIN_PASSWORD`

See [Default Users](default-users) for details.

## Stopping the stack

```bash
docker compose down
# or
make down
```

Database data is persisted in a Docker volume (`mysql_data`) and survives container restarts.

## Upgrading

### Pre-built images

```bash
git pull
docker compose -f docker-compose.release.yml pull
docker compose -f docker-compose.release.yml up -d
```

### Build from source

```bash
git pull
docker compose up --build -d
```

Alembic migrations run automatically on backend startup. The first public release uses schema baseline `001`; future public releases apply incremental migrations from that baseline.
