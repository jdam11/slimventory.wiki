# Automation

SLIM includes an **Automation** area for managing Ansible-related workflows.

## Sections

The Automation section in the UI currently includes:

- **Git Repos** — register and sync Ansible repos or app repos
- **Job Templates** — save reusable playbook execution definitions
- **Automation Runs** — review execution history and run output
- **Vault Credentials** — store encrypted Ansible Vault passwords

The admin-only **SLIM** AI assistant lives under **Overview**, but it uses the automation data model heavily. AI tools wrap job templates and inherit their playbook, targeting, and vault behavior.

## Git Repos

Git repositories are used for two main workflows:

- **Ansible repos** — synced for playbook discovery, execution, and Ansible role import
- **App repos** — scanned for app import workflows

Supported capabilities:

- clone or pull a repository to the shared repo storage
- discover playbooks from synced Ansible repositories
- import Ansible roles from the repo's `roles/` directory
- preview import data from app repositories
- bulk-import app definitions from nested `category/app/` layouts

### Role Import

Ansible-type git repos have an **Import Roles** button that scans the repo's `roles/` directory and discovers all Ansible roles defined there.

The role import flow:

1. Go to **Automation > Git Repos** and click **Import Roles** on any ansible-type repo
2. SLIM scans `roles/` and lists each discovered role with its name, description (from `meta/main.yml`), and variable count (from `defaults/main.yml`)
3. Select or deselect individual roles, edit descriptions, and choose whether to import each role's defaults as Role Fields in SLIM
4. Confirm to create the selected roles and optionally populate their fields

### App Import from Apps Page

The **Apps** page has an **Import from Repo** button in the page header. This provides a shortcut to the app import workflow without navigating to Git Repos first:

1. Click **Import from Repo** on the Apps page
2. A panel lists available app-type git repos with their sync status
3. Use the inline **Sync** button to pull the latest repo data without leaving the page
4. Select a repo to open **BulkAppImportModal**

**BulkAppImportModal improvements:**

- **Select All / None** buttons at the top of the list
- Per-category checkboxes with indeterminate state when only some apps in a category are selected
- Selected/total count display
- Individual app checkboxes within each category

## Job Templates

Job templates let you save an execution definition instead of rebuilding it every time.

A template can include:

- a selected playbook
- inventory targeting rules
- extra vars
- an optional vault credential
- an optional schedule
- optional runbook metadata for monitoring-driven workflows

Templates are intended for repeatable automation runs and scheduled execution. Persisted schedules are restored by the backend at startup.

Runbook metadata currently includes:

- `runbook_enabled`
- `runbook_category`
- `recommended_when`
- `risk_level`
- `alert_match_type`
- `alert_match_value`

These fields let the Monitoring workspace suggest relevant job templates for derived alerts such as host-down, high CPU, high memory, high disk, unhealthy jobs, and noisy services.

The Job Templates page also shows whether a template has been exposed to AI as an enabled tool, a disabled draft, or not exposed at all.

## AI Tools

Admins can expose selected job templates as AI tools from the SLIM AI assistant page.

Each AI tool:

- maps to exactly one existing job template
- has an admin-defined `tool_name`
- includes operator-facing metadata such as description, when-to-use guidance, input hints, example payload, and safety notes
- can be assigned to one or more specialist agents
- may be prefilling by AI using current SLIM context, but is never auto-saved without admin review

AI cannot create repositories, sync repositories, edit inventory, or launch arbitrary playbooks. The only AI-triggered write path is running an enabled AI tool that maps to an existing job template.

## Automation Runs

Automation Runs is the execution history view for playbook runs.

It supports:

- launching ad-hoc playbook runs
- using shared inventory targeting controls for `all`, filtered, or explicit-host inventory runs
- browsing recent run history
- viewing streamed output
- tracking status and exit codes

## Vault Credentials

Vault credentials store Ansible Vault passwords encrypted at rest.

They are designed to be referenced by job templates and automation workflows without exposing plaintext passwords in API responses or the UI. When a scheduled or template-backed run needs one, the backend decrypts it and writes a temporary `0600` vault password file for the sidecar.

## Notes

- Git repos, playbooks, runs, and job templates are readable by authenticated users.
- Vault credentials are admin-only for both reads and writes.
- Mutating automation actions remain admin-only.
- Vault passwords and other secrets are stored encrypted at rest.
- SLIM AI assistant management and chat are admin-only.
- AI may only run existing job templates through enabled AI tools assigned to the active specialist agent.
