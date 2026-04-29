# Configuration

All settings are configured through environment variables in the `.env` file. Copy `.env.example` to `.env` and customize as needed.

## Database

| Variable | Description | Default |
|----------|-------------|---------|
| `DB_HOST` | MySQL hostname | `db` |
| `DB_PORT` | MySQL port | `3306` |
| `DB_USER` | Database user | `slim_user` |
| `DB_PASSWORD` | Database password | **required** |
| `DB_NAME` | Database name | `slim_db` |
| `MYSQL_ROOT_PASSWORD` | MySQL root password | **required** |

## Authentication

| Variable | Description | Default |
|----------|-------------|---------|
| `SECRET_KEY` | JWT signing key (min 32 chars) | **required** |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | JWT access token lifetime | `60` |
| `REFRESH_TOKEN_EXPIRE_DAYS` | Refresh token lifetime | `7` |

## Bootstrap Users

Users are created idempotently on first startup. See [Default Users](default-users).

| Variable | Description | Default |
|----------|-------------|---------|
| `ADMIN_USERNAME` | Admin account username | `admin` |
| `ADMIN_PASSWORD` | Admin account password | **required** |
| `READONLY_USERNAME` | Read-only account username | `viewer` |
| `READONLY_PASSWORD` | Read-only account password | **required** |

## Network and Security

| Variable | Description | Default |
|----------|-------------|---------|
| `CORS_ORIGINS` | Allowed CORS origins (comma-separated) | `http://localhost:3000,http://localhost:5173` |
| `SECURE_COOKIES` | Enable Secure flag on cookies (set `true` behind HTTPS) | `false` |
| `TRUSTED_PROXIES` | CIDRs allowed to set X-Real-IP (comma-separated) | `127.0.0.0/8,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16` |

## Ansible

| Variable | Description | Default |
|----------|-------------|---------|
| `ANSIBLE_INVENTORY_TOKEN` | Static token for script-mode inventory access | unset (disabled) |

## Automation internals

| Variable | Description | Default |
|----------|-------------|---------|
| `ANSIBLE_RUNNER_URL` | Internal URL for the ansible-runner sidecar | `http://ansible-runner:8001` |
| `REPOS_PATH` | Shared path where Git repositories are cloned | `/repos` |

## Monitoring

| Variable | Description | Default |
|----------|-------------|---------|
| `MONITORING_PROMETHEUS_URL` | Base URL for Prometheus API queries | unset |
| `MONITORING_LOKI_URL` | Base URL for Loki API queries | unset |
| `MONITORING_TIMEOUT_SECONDS` | Timeout for Prometheus and Loki requests | `10` |

The home dashboard and Monitoring page use these endpoints to display target health, per-host resource pressure, and recent logs. If either URL is unset or unreachable, the monitoring UI remains available but shows that backend as unavailable.
Use `.env` for the real values in your deployment. Keep `.env.example` blank so private monitoring endpoints are not committed.

## Default App Repository

On first startup, SLIM seeds a default app-type git repo so the App import workflow is ready to use immediately.

| Variable | Description | Default |
|----------|-------------|---------|
| `DEFAULT_APP_REPO_URL` | URL of the default app repo to seed | `https://github.com/tailscale-dev/ScaleTail` |
| `DEFAULT_APP_REPO_NAME` | Display name for the default app repo | `ScaleTail` |

The default repo is [ScaleTail](https://github.com/tailscale-dev/ScaleTail), which provides 98+ pre-configured Tailscale-integrated Docker Compose apps.

Set `DEFAULT_APP_REPO_URL=` (empty string) to disable seeding entirely. This setting is only evaluated on first startup — changing it later has no effect unless the database is reset.

## SLIM AI Assistant

The SLIM AI assistant does not use provider credentials or model configuration from `.env`.

- Admins configure providers in the UI (Settings panel, accessible via the toggle button on the assistant page).
- Supported provider types are `Ollama` and `OpenAI-compatible`.
- Provider API keys are optional and stored encrypted at rest in the database.
- The global enablement flag is stored in the database, not in `.env`.
- Admins configure agents, per-agent models, system prompts, AI tools, and prompt-assist flows in the UI.
- AI uses a zero-trust model and cannot access secret-bearing records.
- The only allowed AI-triggered write is running an enabled AI tool that wraps an existing job template.

## Proxmox

| Variable | Description | Default |
|----------|-------------|---------|
| `PROXMOX_ENCRYPTION_KEY` | Fernet key for encrypting stored credentials | derived from `SECRET_KEY` |
| `PROXMOX_SYNC_TIMEOUT_SECONDS` | Timeout for Proxmox API calls during sync | `20` |
| `PROXMOX_DEFAULT_ENVIRONMENT_ID` | Default environment for auto-created hosts | unset |
| `PROXMOX_DEFAULT_HOST_TYPE_ID` | Default host type for auto-created hosts | unset |
| `PROXMOX_DEFAULT_VLAN_ID` | Default VLAN for auto-created hosts | unset |
| `PROXMOX_DEFAULT_ROLE_ID` | Default role for auto-created hosts | unset |

## Backups

| Variable | Description | Default |
|----------|-------------|---------|
| `BACKUP_DIR` | Path inside container for backup files | `/backups` |
| `BACKUP_SCHEDULER_JOB_ID` | APScheduler job ID for scheduled backups | `db-backup-job` |

## Internal scheduler IDs

| Variable | Description | Default |
|----------|-------------|---------|
| `PROXMOX_SCHEDULER_JOB_ID` | APScheduler job ID for Proxmox sync | `proxmox-sync-job` |

The `./backups` directory on the host is bind-mounted to `/backups` in the backend container. Backup encryption uses a key derived from `SECRET_KEY` via HKDF — see [Database Backups](database-backups).

## Logging

| Variable | Description | Default |
|----------|-------------|---------|
| `LOG_LEVEL` | Logging level (`DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL`) | `INFO` |

> Setting `LOG_LEVEL=DEBUG` also enables the Swagger API docs at `/api/docs`.

## Generating keys

```bash
# SECRET_KEY (64 hex characters)
python -c "import secrets; print(secrets.token_hex(32))"

# PROXMOX_ENCRYPTION_KEY (Fernet key)
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
```
