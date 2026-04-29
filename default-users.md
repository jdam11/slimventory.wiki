# Default Users

SLIM seeds two user accounts on first startup using values from your `.env` file.

## Accounts

| Role | Username Variable | Password Variable | Default Username |
|------|-------------------|-------------------|------------------|
| Admin | `ADMIN_USERNAME` | `ADMIN_PASSWORD` | `admin` |
| Readonly | `READONLY_USERNAME` | `READONLY_PASSWORD` | `viewer` |

## Roles

- **Admin** — full read/write access to all resources. Can create, update, and delete records, manage users, and configure Proxmox integration.
- **Readonly** — read-only access to all resources. Receives `403 Forbidden` on any create, update, or delete operation.

## User management

Admins can manage users through the web UI or the API:

- `GET /api/auth/users` — list all users
- `POST /api/auth/users` — create a new user
- `PATCH /api/auth/users/{id}` — update a user (role, password, active status)
- `DELETE /api/auth/users/{id}` — delete a user

## Password policy

Passwords must meet the following requirements:

- Minimum 8 characters
- At least one uppercase letter
- At least one lowercase letter
- At least one digit

## Changing passwords

Users can change their own password via `POST /api/auth/change-password` or through the UI. Admins can reset any user's password through user management.

> **Important:** Change the default passwords before exposing the app outside your local network.
