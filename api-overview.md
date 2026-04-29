# API Overview

SLIM exposes a RESTful JSON API at `/api`. All endpoints follow consistent conventions.

## Base URL

```
http://localhost:3000/api
```

The frontend Nginx proxy forwards `/api` requests to the FastAPI backend.

## Authentication

Most endpoints require authentication. Three methods are supported:

| Method | Header / Mechanism | Use Case |
|--------|-------------------|----------|
| Bearer token | `Authorization: Bearer <jwt>` | API clients |
| httpOnly cookie | `access_token` cookie (set on login) | Web UI |
| Inventory token | `X-Inventory-Token` header | Ansible inventory only |

### Login

```bash
POST /api/auth/login
Content-Type: application/json

{
  "username": "admin",
  "password": "your-password"
}
```

Returns a JWT token in the response body and sets an httpOnly cookie.

## Authorization

| Role | Permissions |
|------|------------|
| Admin | Read + write (create, update, delete) and AI Ops access |
| Readonly | Read only on non-admin resources (`403` on mutations and AI Ops) |

This same rule applies to most resources, including Git repos, job templates, and automation runs.

Current exception:

- vault credentials are admin-only for both reads and writes
- database backups are admin-only
- all AI Ops routes are admin-only

## Pagination

List endpoints support pagination with query parameters:

| Parameter | Description | Default | Max |
|-----------|-------------|---------|-----|
| `skip` | Number of records to skip | `0` | — |
| `limit` | Number of records to return | `50` | `1000` |

## Response format

- **Success:** JSON response with the resource or list of resources
- **Validation error:** `422` with Pydantic validation details
- **Auth error:** `401 Unauthorized` (missing/expired token) or `403 Forbidden` (insufficient role)
- **Not found:** `404`
- **Rate limited:** `429 Too Many Requests` (login endpoint: 5/minute per IP)

## Streaming endpoints

SLIM uses server-sent events for long-lived output streams:

- `/playbook-runs/{id}/stream` for automation run output
- `/ai/chat/stream` for streamed AI Ops replies
- `/ai/admin/prompt-assist/stream` for streamed system-prompt improvement drafts

AI streams emit JSON events such as `message_start`, `chunk`, `message_complete`, and `error`.

## Interactive docs

When `LOG_LEVEL=DEBUG`, Swagger UI is available at:

```
http://localhost:3000/api/docs
```

## Health check

```bash
GET /api/health
```

Returns `200 OK` when the backend is running. Used by Docker for health checks.

## Automation API areas

SLIM now exposes a dedicated automation surface alongside the inventory API:

- Git repo registration and sync
- discovered Ansible playbooks
- ad-hoc automation runs
- saved job templates and schedules
- vault credential management
- monitoring summaries and derived alerts
- AI providers, agents, AI tools, conversations, and bounded job-template-backed execution

See [API Endpoints](api-endpoints) for the full path list.
