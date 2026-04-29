# First Login and Admin Checklist

This page covers the first admin login and the minimum checks before users start using SLIM.

## 1. Log In As Admin

Use the values from `.env`:

| Field | Value |
|-------|-------|
| Username | `ADMIN_USERNAME`, default `admin` |
| Password | `ADMIN_PASSWORD` |

After logging in, confirm that the sidebar loads and the dashboard is visible.

## 2. Review Bootstrap Users

SLIM creates an admin user and a read-only user on startup. Review both under user management.

Recommended first actions:

- Keep at least one admin account active.
- Change bootstrap passwords after first login.
- Disable or rename the read-only account if you do not plan to share it.
- Create named accounts for real users instead of sharing the admin login.

See [Default Users](default-users).

## 3. Check Security Settings

Before exposing SLIM beyond your local machine or private network:

- Set `SECURE_COOKIES=true` when using HTTPS.
- Set `CORS_ORIGINS` to your real UI origin.
- Restrict `TRUSTED_PROXIES` to the network or proxy that actually fronts SLIM.
- Keep `LOG_LEVEL=INFO` or higher unless debugging.
- Keep the `ansible-runner` sidecar internal; do not publish port `8001`.

See [Security](security).

## 4. Confirm Admin-Only Areas

Admins can manage:

- Users
- Lookup tables
- Hosts and role assignments
- Credentials
- Git repos
- Job templates
- Backups and restores
- AI providers, agents, and tools

Read-only users can inspect most inventory and operational data but cannot mutate records.

## 5. Decide Your Setup Scope

Before adding data, choose the first slice of infrastructure you want to model. A good first slice is one environment and a handful of well-known hosts.

Avoid importing everything immediately. SLIM works best when lookup tables and naming conventions are clear before a large import.

## Next Step

Continue to [Build Your Inventory Model](setup-inventory-model).
