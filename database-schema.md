# Database Schema

SLIM uses MySQL 8 with SQLAlchemy 2 ORM models. The schema is initialized from `db/schema.sql` on first container start.

## High-level groups

The schema is easiest to understand in six areas:

- inventory and lookup tables
- per-host enrichment tables
- Proxmox sync tables
- automation and Git tables
- backup tables
- AI Ops tables

## Core tables

### Host

The central table. The `id` field is the Proxmox VMID (not auto-increment) for synced hosts.

| Column | Type | Description |
|--------|------|-------------|
| id | INT PK | Proxmox VMID or manual ID |
| name | VARCHAR | Hostname |
| ipv4 | VARCHAR | IP address |
| mac | VARCHAR | MAC address |
| environment_id | FK | Environment |
| host_type_id | FK | Host type |
| vlan_id | FK | VLAN |
| role_id | FK | Role |
| status_id | FK | Host status |
| domain_internal_id | FK | Internal domain |
| domain_external_id | FK | External domain |
| k3s_cluster_id | FK | K3s cluster (optional) |
| proxmox_node | VARCHAR | Proxmox node name |
| proxmox_host_id | FK | Proxmox credential source |
| last_synced_at | DATETIME | Last Proxmox sync time |
| notes | TEXT | Free-text notes |

### Lookup tables

All follow the same pattern: `id` (auto PK), `name` (unique), optional extra fields.

| Table | Extra Fields |
|-------|-------------|
| Environment | — |
| HostType | — |
| HostStatus | — |
| Vlan | vlan_id, subnet, description |
| Role | description |
| App | description |
| Datastore | description |
| Domain | — |
| K3sCluster | environment_id (FK) |

### Host-related tables

| Table | Key Fields | Description |
|-------|-----------|-------------|
| HostResource | host_id, cpu_sockets, cpu_cores, ram_mb | 1:1 with Host |
| HostStorage | host_id, purpose, datastore_id, size_gb | Multiple per host |
| HostApp | host_id, app_id | Many-to-many |

### Custom field tables

| Table | Description |
|-------|-------------|
| AppField | Field definitions per app |
| RoleField | Field definitions per role |
| StatusField | Field definitions per status |
| HostAppField | Per-host app field overrides (host_id, app_id, field_id) |
| HostRoleField | Per-host role field overrides |
| HostStatusField | Per-host status field overrides |
| AnsibleDefault | Global Ansible variables |
| HostAnsibleVar | Per-host Ansible variable overrides |

### Proxmox tables

| Table | Description |
|-------|-------------|
| ProxmoxCredential | Encrypted cluster credentials |
| ProxmoxNodeStorage | Synced storage pools per node |
| ProxmoxSyncSchedule | Cron schedule (single row) |
| ProxmoxSyncRun | Sync run history with status and stats |
| ProxmoxPendingHost | Queued VMs awaiting promotion |

### Automation tables

| Table | Description |
|-------|-------------|
| GitRepo | Git repository definitions for Ansible repos and app repos |
| AnsiblePlaybook | Discovered playbook paths inside synced Ansible repos |
| PlaybookRun | Ad-hoc or template-backed playbook execution history |
| VaultCredential | Encrypted Ansible Vault password records |
| JobTemplate | Reusable automation definitions including targeting, extra vars, runbook metadata, and optional vault binding |
| JobTemplateSchedule | Persisted cron schedule for a job template |

### Backup tables

| Table | Description |
|-------|-------------|
| AppBackupConfig | Global backup schedule and retention settings |
| AppBackupHistory | Backup/restore execution history |

### Auth tables

| Table | Description |
|-------|-------------|
| AppUser | Users with Argon2 hashed passwords and roles |

### AI Ops tables

| Table | Description |
|-------|-------------|
| AiProvider | Admin-managed Ollama or OpenAI-compatible provider definitions with encrypted optional API keys |
| AiFeatureSettings | Global `Agentic NOC / IT` enablement state |
| AiAgent | Built-in and custom agent definitions, including system prompts and provider/model overrides |
| AiTool | Admin-managed AI tool definitions backed by job templates |
| AiAgentTool | Join table assigning AI tools to eligible specialist agents |
| AiUserPreference | Optional per-user AI preference storage |
| AiConversation | Admin-scoped saved AI conversations |
| AiMessage | Stored conversation messages, context summaries, and agent attribution |

## Key relationships

- `PlaybookRun.job_template_id` links an execution back to the template that launched it.
- `AiTool.job_template_id` maps one AI tool to one existing job template.
- `AiAgentTool` determines which specialist agents may use which AI tools.
- `AiMessage.agent_id` records which agent produced a stored assistant message.
- Monitoring alert suggestions do not have their own table; they are derived at request time from runbook-enabled `JobTemplate` rows and AI tool assignments.
