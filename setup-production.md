# Prepare for Production Use

This page covers the checks to complete before sharing SLIM with other users or depending on it operationally.

## Security Checklist

- [ ] `SECRET_KEY` is unique and at least 32 characters.
- [ ] `DB_PASSWORD` and `MYSQL_ROOT_PASSWORD` are strong.
- [ ] Bootstrap passwords have been changed or accounts replaced.
- [ ] `SECURE_COOKIES=true` is enabled behind HTTPS.
- [ ] `CORS_ORIGINS` lists only real trusted origins.
- [ ] `TRUSTED_PROXIES` matches your reverse proxy network.
- [ ] `LOG_LEVEL=INFO` or higher is set.
- [ ] The `ansible-runner` sidecar is not exposed publicly.
- [ ] Inventory API keys are named, scoped, and rotated when needed.

See [Security](security).

## Data Checklist

- [ ] Lookup tables are populated enough for valid host creation.
- [ ] Host naming conventions are clear.
- [ ] Roles and statuses are understandable to users.
- [ ] Secrets are marked as secret fields.
- [ ] Inventory Explorer has been checked for representative hosts.
- [ ] Proxmox pending hosts have been reviewed before promotion.

## Backup Checklist

- [ ] Manual backup has been created.
- [ ] Backup download has been tested.
- [ ] Backup retention is configured.
- [ ] Scheduled backups are enabled if desired.
- [ ] Restore impact is understood: restore replaces the database state.

See [Database Backups](database-backups).

## User Readiness Checklist

- [ ] Admin users have individual accounts.
- [ ] Read-only users have individual or clearly scoped shared accounts.
- [ ] Users know where to find hosts.
- [ ] Users know that read-only access cannot mutate inventory.
- [ ] Operators know which job templates are approved to run.
- [ ] API users have inventory API keys instead of personal session tokens.

## Operations Checklist

- [ ] Proxmox sync schedule is reviewed.
- [ ] Monitoring endpoints are reachable if monitoring is enabled.
- [ ] Git repo credentials are scoped and tested.
- [ ] Job templates are reviewed before scheduling.
- [ ] AI providers and tools are reviewed before enabling AI Ops.

## Upgrade Checklist

For release-image installs:

```bash
git pull
docker compose -f docker-compose.release.yml pull
docker compose -f docker-compose.release.yml up -d
```

For source builds:

```bash
git pull
docker compose up --build -d
```

Migrations run automatically on backend startup.

## Ongoing Maintenance

Review these items periodically:

- User accounts and roles
- Inventory API keys
- Backup history
- Failed automation runs
- Proxmox pending hosts
- Git repo sync errors
- AI tools and provider access

## Setup Complete

After these checks are complete, SLIM is ready for normal users and operators. Use [Home](Home) as the ongoing entry point and [API Overview](api-overview) for integration work.
