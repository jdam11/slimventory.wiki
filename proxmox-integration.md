# Proxmox Integration

SLIM can automatically sync VMs and containers from one or more Proxmox VE clusters into the inventory.

## Setup

### 1. Add Proxmox credentials

Navigate to the **Proxmox** page in the UI, or use the API:

```bash
POST /api/proxmox/credentials
```

SLIM supports two authentication methods:

- **API Token** — a Proxmox API token ID and secret
- **Username/Password** — a Proxmox user account

Credentials can be created without authentication details (as **inactive**) and activated later once the auth fields are filled in. Credentials are encrypted at rest with Fernet. See [Field Encryption](field-encryption).

### Bulk import

Import multiple credentials at once from a YAML or JSON file via the **Import** button on the Proxmox page. Both array format and multi-document (`---` separated) YAML are supported.

**Basic import (inactive credentials):**

```yaml
---
- name: pve10
  url: https://10.10.3.10:8006
  verify_tls: false

- name: pve11
  url: https://10.10.3.11:8006
  verify_tls: false
```

**Import with auth fields (automatically activated):**

Auth details can be included inline. Credentials with complete auth fields are automatically set to `is_active=true` on import.

For API token authentication:

```yaml
---
- name: pve10
  url: https://10.10.3.10:8006
  verify_tls: false
  auth_type: token
  token_id: automation@pam!slim
  token_secret: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx

- name: pve11
  url: https://10.10.3.11:8006
  verify_tls: false
  auth_type: token
  token_id: automation@pam!slim
  token_secret: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

For username/password authentication:

```yaml
---
- name: pve10
  url: https://10.10.3.10:8006
  verify_tls: false
  auth_type: password
  username: automation@pam
  password: s3cr3t
```

Or with `---` document separators:

```yaml
---
name: pve10
url: https://10.10.3.10:8006
verify_tls: false
auth_type: token
token_id: automation@pam!slim
token_secret: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
---
name: pve11
url: https://10.10.3.11:8006
verify_tls: false
```

Credentials without auth fields are created as **inactive** and can be activated after adding auth details. Credentials with complete auth fields are created as **active** immediately.

API:

```bash
POST /api/proxmox/credentials/import
{
  "items": [
    {"name": "pve10", "base_url": "https://10.10.3.10:8006", "verify_tls": false}
  ]
}
```

### 2. Configure defaults (recommended)

Set these environment variables so auto-created hosts get sensible defaults:

```env
PROXMOX_DEFAULT_ENVIRONMENT_ID=1
PROXMOX_DEFAULT_HOST_TYPE_ID=1
PROXMOX_DEFAULT_VLAN_ID=1
PROXMOX_DEFAULT_ROLE_ID=1
```

Without defaults, new hosts go to the pending queue for manual review. See [Proxmox Pending Hosts](proxmox-pending-hosts).

### 3. Trigger a sync

- **Manual:** click **Sync Now** in the UI, or `POST /api/proxmox/sync`
- **Scheduled:** configure a cron schedule via the UI or `PATCH /api/proxmox/schedule`

## What gets synced

| Data | Source | Destination |
|------|--------|-------------|
| VMs and containers | Proxmox nodes | `hosts` table (VMID = host ID) |
| CPU and RAM | Cluster resources | `host_resources` table |
| Disks | VM/container config | `host_storage` table |
| Storage pools | Node storage | `proxmox_node_storage` table |
| VM tags | `app:<name>`, `status:<name>` | App and status assignments |

### Tag mapping

Proxmox VM tags are used to automatically assign apps and statuses:

- `app:nginx` — assigns the "nginx" app to the host
- `status:active` — sets the host status to "active"

Apps and statuses referenced by tags are auto-created if they don't exist.

## Scheduling

Configure automatic syncs with a cron expression:

```bash
PATCH /api/proxmox/schedule
{
  "cron_expression": "*/30 * * * *",
  "timezone": "America/New_York"
}
```

The schedule uses APScheduler for background execution. Only one sync runs at a time — concurrent syncs are prevented with locking.

## Sync history

View past sync runs and their results:

```bash
GET /api/proxmox/runs
```

Each run records status (success/failure), duration, and statistics (hosts created, updated, errors).

## SSL/TLS

By default, SLIM verifies SSL certificates when connecting to Proxmox. If your Proxmox instance uses a self-signed certificate, you can configure the credential to skip verification (a warning will be logged).
