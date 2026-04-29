# Install and Start SLIM

This page gets SLIM running for the first time. For full reference details, see [Installation](installation) and [Configuration](configuration).

## Requirements

- Docker Engine 20.10 or newer
- Docker Compose v2
- At least 1 GB free RAM
- A hostname or IP where users will access the web UI

## 1. Clone The Repository

```bash
git clone https://github.com/jdam11/slimventory slim
cd slim
```

## 2. Create `.env`

```bash
cp .env.example .env
```

Edit `.env` and set at least these values:

```env
SECRET_KEY=<64-character-random-secret>
DB_PASSWORD=<strong-database-password>
MYSQL_ROOT_PASSWORD=<strong-root-password>
ADMIN_PASSWORD=<strong-admin-password>
READONLY_PASSWORD=<strong-readonly-password>
```

Generate a `SECRET_KEY`:

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

## 3. Choose Release Images Or Local Build

Use release images for normal installs:

```bash
docker compose -f docker-compose.release.yml pull
docker compose -f docker-compose.release.yml up -d
```

Build locally when developing or testing local code changes:

```bash
docker compose up --build -d
```

## 4. Open The App

Open:

```text
http://localhost:3000
```

If SLIM is on another host, replace `localhost` with that host's address.

## 5. Confirm Health

The health endpoint should return `{"status":"ok"}`:

```text
http://localhost:3000/api/health
```

## 6. Confirm Persistence

SLIM stores database data in the `mysql_data` Docker volume. Stopping and starting containers does not erase the database.

```bash
docker compose down
docker compose -f docker-compose.release.yml up -d
```

Do not remove Docker volumes unless you intentionally want to reset the database.

## Next Step

Continue to [First Login and Admin Checklist](setup-first-login).
