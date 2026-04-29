# Database Backups

SLIM provides encrypted database backup and restore through the web UI and API. All backups are encrypted at rest — plaintext database dumps never touch disk.

## Overview

- Backups use `mysqldump` piped directly through Fernet encryption
- Encryption key is derived from `SECRET_KEY` via HKDF (isolated from field encryption)
- Backup files are stored on the host filesystem at `./backups`
- Scheduled backups use APScheduler (same infrastructure as Proxmox sync)
- All operations are audit-logged and require admin access

## Using the UI

Navigate to the **Backups** page from the sidebar.

### Configuration

- **Schedule toggle** — enable/disable automatic backups
- **Cron expression** — standard 5-field cron format (e.g., `0 2 * * *` for daily at 2 AM)
- **Timezone** — timezone for the cron schedule
- **Retention count** — maximum number of backups to keep (oldest are pruned automatically)

### Manual backup

Click **Backup Now** to trigger an immediate backup. The backup runs in the background — refresh the history table to see progress.

### Restore

1. Find the backup in the history table
2. Click the restore icon
3. Type `RESTORE` in the confirmation dialog
4. Click **Restore** to overwrite the current database

**Warning:** Restore is destructive. The current database is completely replaced with the backup contents.

### Download

Click the download icon to save the encrypted backup file. Downloaded files remain encrypted and can only be restored through the SLIM API using an instance with the same `SECRET_KEY`.

## API Reference

All endpoints are under `/api/backups` and require admin authentication.

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/backups/config` | Get schedule and retention configuration |
| `PATCH` | `/backups/config` | Update configuration |
| `POST` | `/backups/trigger` | Trigger a manual backup (returns 202) |
| `GET` | `/backups/history` | List backup history (paginated, newest first) |
| `GET` | `/backups/{id}/download` | Download encrypted backup file |
| `POST` | `/backups/restore` | Restore from a backup |
| `DELETE` | `/backups/{id}` | Delete a backup file and history record |

### Example: Update schedule

```bash
PATCH /api/backups/config
{
  "schedule_enabled": true,
  "cron_expression": "0 2 * * *",
  "timezone": "America/New_York",
  "retention_count": 10
}
```

### Example: Trigger backup

```bash
POST /api/backups/trigger
```

### Example: Restore

```bash
POST /api/backups/restore
{
  "backup_id": 5,
  "confirm": true
}
```

## Configuration

| Variable | Description | Default |
|----------|-------------|---------|
| `BACKUP_DIR` | Path inside container for backup files | `/backups` |
| `BACKUP_SCHEDULER_JOB_ID` | APScheduler job ID | `db-backup-job` |

The `./backups` directory on the host is bind-mounted to `/backups` in the backend container via `docker-compose.yml`.

## Security

### Encryption

- Backups are encrypted with **Fernet** symmetric encryption (AES-128-CBC + HMAC-SHA256)
- The encryption key is derived from `SECRET_KEY` using **HKDF** with the info string `slim-backup-encryption`, isolating it from other encryption keys in the system
- Data is encrypted in 64 KB chunks using a length-prefixed streaming format
- Each chunk includes HMAC authentication — tampering is detected per-chunk

### Credential handling

MySQL credentials for `mysqldump` and `mysql` are passed via a temporary defaults file (`--defaults-extra-file`) with mode `0600`, never on the command line (where they would be visible in `/proc`).

### Concurrency

A threading lock prevents simultaneous backup or restore operations.

### Audit trail

All backup operations (create, restore, download, delete) are logged to the security audit log with the admin username and client IP.

## Important notes

- **Key dependency:** Backups are tied to `SECRET_KEY`. If you change or lose your `SECRET_KEY`, existing backups become unrecoverable.
- **Storage:** Backup files live on the host filesystem. Ensure adequate disk space and include `./backups` in your host-level backup strategy.
- **Restore scope:** Restore replaces the entire database. The `app_backup_config` and `app_backup_history` tables are also restored to their state at backup time, but the encrypted files on disk persist independently.
