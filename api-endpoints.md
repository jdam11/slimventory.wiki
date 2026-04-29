# API Endpoints

Complete reference of all SLIM API endpoints. All paths are relative to `/api`.

## Authentication & Users

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `POST` | `/auth/login` | None | Login with username/password |
| `POST` | `/auth/token` | None | OAuth2 form login (Swagger compatible) |
| `POST` | `/auth/logout` | User | Logout and clear cookie |
| `GET` | `/auth/me` | User | Get current user info |
| `POST` | `/auth/change-password` | User | Change own password |
| `GET` | `/auth/users` | Admin | List all users |
| `POST` | `/auth/users` | Admin | Create a user |
| `PATCH` | `/auth/users/{id}` | Admin | Update a user |
| `DELETE` | `/auth/users/{id}` | Admin | Delete a user |

## Admin

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `GET` | `/admin/log-level` | Admin | Get current log level |
| `PATCH` | `/admin/log-level` | Admin | Change log level at runtime |

## Lookup Tables

All lookup tables share the same CRUD pattern:

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `GET` | `/{table}` | User | List all entries |
| `GET` | `/{table}/{id}` | User | Get single entry |
| `POST` | `/{table}` | Admin | Create entry |
| `PATCH` | `/{table}/{id}` | Admin | Update entry |
| `DELETE` | `/{table}/{id}` | Admin | Delete entry |

Available `{table}` values:

| Path | Resource |
|------|----------|
| `/environments` | Environments |
| `/host-types` | Host types |
| `/host-statuses` | Host statuses |
| `/vlans` | VLANs |
| `/roles` | Roles |
| `/apps` | Applications |
| `/datastores` | Datastores |
| `/domains` | Domains |
| `/k3s-clusters` | K3s clusters |

## Hosts

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `GET` | `/hosts` | User | List hosts (paginated) |
| `GET` | `/hosts/{id}` | User | Get a host |
| `POST` | `/hosts` | Admin | Create a host |
| `PATCH` | `/hosts/{id}` | Admin | Update a host |
| `DELETE` | `/hosts/{id}` | Admin | Delete a host |
| `POST` | `/hosts/{id}/recycle` | Admin | Delete and re-queue from Proxmox |

## Host Related

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `GET` | `/host-resources` | User | List host resources |
| `GET` | `/host-resources/{id}` | User | Get host resource |
| `POST` | `/host-resources` | Admin | Create host resource |
| `PATCH` | `/host-resources/{id}` | Admin | Update host resource |
| `DELETE` | `/host-resources/{id}` | Admin | Delete host resource |
| `GET` | `/host-storage` | User | List host storage |
| `POST` | `/host-storage` | Admin | Create host storage entry |
| `PATCH` | `/host-storage/{id}` | Admin | Update host storage |
| `DELETE` | `/host-storage/{id}` | Admin | Delete host storage |
| `GET` | `/host-apps` | User | List host-app assignments |
| `POST` | `/host-apps` | Admin | Assign app to host |
| `POST` | `/host-apps/bulk` | Admin | Bulk assign apps |
| `DELETE` | `/host-apps/{id}` | Admin | Remove app from host |

## Custom Fields

### Field definitions (same CRUD pattern as lookup tables)

| Path | Resource |
|------|----------|
| `/app-fields` | App field definitions |
| `/role-fields` | Role field definitions |
| `/status-fields` | Status field definitions |

### Per-host field overrides

| Path | Resource |
|------|----------|
| `/host-app-fields` | Per-host app field values |
| `/host-role-fields` | Per-host role field values |
| `/host-status-fields` | Per-host status field values |
| `/host-ansible-vars` | Per-host Ansible variable overrides |
| `/ansible-defaults` | Global Ansible defaults |

## Role Matrix

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `GET` | `/role-matrix/` | User | Get the full matrix — all hosts, roles, and current assignments |
| `POST` | `/role-matrix/toggle` | Admin | Add or remove a single host/role assignment; auto-increments priority |

### Toggle request body

```json
{
  "host_id": 12,
  "role_id": 3,
  "priority": null
}
```

`priority` is optional. If omitted, the assignment is appended at the next available priority for that host. If the assignment already exists, it is removed regardless of `priority`.

### Toggle response

```json
{
  "host_id": 12,
  "role_id": 3,
  "action": "added",
  "priority": 4
}
```

`action` is `"added"` or `"removed"`.

## Inventory

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `GET` | `/inventory` | User | List inventory (paginated JSON) |
| `GET` | `/inventory/export` | User | Export inventory as CSV |
| `GET` | `/inventory/ansible` | User/Token | Ansible dynamic inventory |

## Monitoring

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `GET` | `/monitoring/overview` | User | Combined Prometheus/Loki status, target summary, host health, and recent logs |
| `GET` | `/monitoring/alerts` | User | Derived alerts with suggested runbooks and AI availability |
| `GET` | `/monitoring/logs` | User | Recent Loki log lines, optionally filtered by `host_id` and `service_name` |

## Agentic AI Ops

All `/ai/*` routes are currently admin-only.

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `GET` | `/ai/providers` | Admin | List enabled AI providers without secrets |
| `GET` | `/ai/conversations` | Admin | List the current admin user's saved conversations |
| `POST` | `/ai/conversations` | Admin | Create an empty conversation |
| `GET` | `/ai/conversations/{id}` | Admin | Get one conversation with messages |
| `DELETE` | `/ai/conversations/{id}` | Admin | Delete one of the current admin user's conversations |
| `POST` | `/ai/chat/stream` | Admin | Stream a manager-routed AI Ops reply over SSE |
| `GET` | `/ai/admin/settings` | Admin | Read the global `Agentic NOC / IT` feature setting |
| `PATCH` | `/ai/admin/settings` | Admin | Enable or disable `Agentic NOC / IT` |
| `GET` | `/ai/admin/providers` | Admin | List all AI providers without exposing API keys |
| `GET` | `/ai/admin/providers/{provider_id}/models` | Admin | Discover available models from a provider |
| `POST` | `/ai/admin/providers` | Admin | Create an AI provider |
| `PATCH` | `/ai/admin/providers/{id}` | Admin | Update an AI provider |
| `DELETE` | `/ai/admin/providers/{id}` | Admin | Delete an AI provider |
| `GET` | `/ai/admin/agents` | Admin | List built-in and custom AI agents |
| `POST` | `/ai/admin/agents` | Admin | Create a custom specialist AI agent |
| `PATCH` | `/ai/admin/agents/{agent_id}` | Admin | Update an AI agent, model, or system prompt |
| `DELETE` | `/ai/admin/agents/{agent_id}` | Admin | Delete a custom AI agent |
| `POST` | `/ai/admin/prompt-assist/stream` | Admin | Stream an improved system prompt draft using current SLIM lab context |
| `GET` | `/ai/admin/tool-candidates` | Admin | List job templates that can be exposed as AI tools |
| `GET` | `/ai/admin/tools` | Admin | List AI tool definitions and their assigned agents |
| `POST` | `/ai/admin/tools` | Admin | Create an AI tool backed by a job template |
| `PATCH` | `/ai/admin/tools/{tool_id}` | Admin | Update an AI tool definition |
| `DELETE` | `/ai/admin/tools/{tool_id}` | Admin | Delete an AI tool definition |
| `POST` | `/ai/admin/tools/prefill` | Admin | Generate an AI-prefilled draft for AI tool metadata |

## Automation

### Git repos and playbook discovery

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `GET` | `/git-repos` | User | List Git repos |
| `GET` | `/git-repos/{id}` | User | Get a Git repo |
| `POST` | `/git-repos` | Admin | Create a Git repo |
| `PATCH` | `/git-repos/{id}` | Admin | Update a Git repo |
| `DELETE` | `/git-repos/{id}` | Admin | Delete a Git repo |
| `POST` | `/git-repos/{id}/sync` | Admin | Clone/pull and refresh playbook discovery |
| `POST` | `/git-repos/{id}/preview-import` | Admin | Preview single app import from repo root |
| `POST` | `/git-repos/{id}/bulk-preview-import` | Admin | Preview nested bulk app imports |
| `POST` | `/git-repos/{id}/bulk-import` | Admin | Import selected apps from a nested repo layout |
| `GET` | `/ansible-playbooks` | User | List discovered playbooks |

### Automation runs

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `GET` | `/playbook-runs` | User | List automation runs |
| `GET` | `/playbook-runs/{id}` | User | Get a single run |
| `GET` | `/playbook-runs/{id}/stream` | User | Stream live run output over SSE |
| `POST` | `/playbook-runs` | Admin | Launch an ad-hoc run |
| `DELETE` | `/playbook-runs/{id}` | Admin | Cancel a running run |

### Job templates

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `GET` | `/job-templates` | User | List job templates |
| `GET` | `/job-templates/{id}` | User | Get a job template |
| `POST` | `/job-templates` | Admin | Create a job template |
| `PATCH` | `/job-templates/{id}` | Admin | Update a job template |
| `DELETE` | `/job-templates/{id}` | Admin | Delete a job template |
| `POST` | `/job-templates/{id}/run` | Admin | Launch a run from a template |
| `GET` | `/job-templates/{id}/runs` | User | List runs created from a template |
| `GET` | `/job-templates/{id}/schedule` | User | Get the template schedule |
| `PUT` | `/job-templates/{id}/schedule` | Admin | Create or replace the template schedule |
| `DELETE` | `/job-templates/{id}/schedule` | Admin | Delete the template schedule |

### Vault credentials

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `GET` | `/vault-credentials` | Admin | List vault credentials |
| `GET` | `/vault-credentials/{id}` | Admin | Get a vault credential |
| `POST` | `/vault-credentials` | Admin | Create a vault credential |
| `PATCH` | `/vault-credentials/{id}` | Admin | Update a vault credential |
| `DELETE` | `/vault-credentials/{id}` | Admin | Delete a vault credential |

## Database Backups

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `GET` | `/backups/config` | Admin | Get backup schedule and retention config |
| `PATCH` | `/backups/config` | Admin | Update backup config |
| `POST` | `/backups/trigger` | Admin | Trigger manual backup |
| `GET` | `/backups/history` | Admin | List backup history |
| `GET` | `/backups/{id}/download` | Admin | Download encrypted backup file |
| `POST` | `/backups/restore` | Admin | Restore database from backup |
| `DELETE` | `/backups/{id}` | Admin | Delete a backup |

## Proxmox

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `GET` | `/proxmox/credentials` | Admin | List credentials |
| `POST` | `/proxmox/credentials` | Admin | Add credentials |
| `POST` | `/proxmox/credentials/import` | Admin | Bulk import credentials from YAML/JSON |
| `PATCH` | `/proxmox/credentials/{id}` | Admin | Update credentials |
| `DELETE` | `/proxmox/credentials/{id}` | Admin | Delete credentials |
| `GET` | `/proxmox/schedule` | Admin | Get sync schedule |
| `PATCH` | `/proxmox/schedule` | Admin | Update sync schedule |
| `POST` | `/proxmox/sync` | Admin | Trigger manual sync |
| `GET` | `/proxmox/runs` | Admin | List sync run history |
| `GET` | `/proxmox/pending` | Admin | List pending hosts |
| `PATCH` | `/proxmox/pending/{id}` | Admin | Update pending host fields |
| `POST` | `/proxmox/pending/{id}/promote` | Admin | Promote to real host |
| `POST` | `/proxmox/pending/bulk-promote` | Admin | Bulk promote |
| `DELETE` | `/proxmox/pending/{id}` | Admin | Dismiss pending host |
| `POST` | `/proxmox/pending/bulk-dismiss` | Admin | Bulk dismiss |
| `GET` | `/proxmox/node-storage` | Admin | List Proxmox storage pools |

## System

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `GET` | `/health` | None | Health check |
