# Set Up Automation and Integrations

This page connects SLIM inventory to Ansible, Proxmox, monitoring, backups, and optional AI-assisted operations.

## 1. Export Ansible Inventory

SLIM exposes dynamic inventory at:

```text
/api/inventory/ansible
```

Create a managed inventory API key in the admin UI and send it with `X-Inventory-Token`.

```bash
curl -fsS -H "X-Inventory-Token: <token>" https://your-host/api/inventory/ansible > inventory.json
ansible-inventory -i inventory.json --list
```

See [Ansible Dynamic Inventory](ansible-dynamic-inventory).

## 2. Add Git Repositories

Go to **Automation > Git Repos**.

Use an **Ansible repo** for:

- Playbook discovery
- Role import
- Job templates
- Automation runs

Use an **App repo** for:

- App discovery
- Bulk app imports

Keep repository credentials scoped to the minimum access needed.

## 3. Import Roles

If your Ansible repo has a `roles/` directory, use **Import Roles**.

This can create SLIM roles and optionally import role defaults as role fields. Review imported fields before relying on them in production automation.

## 4. Discover Playbooks

Sync the repo and review discovered playbooks.

Only create job templates for playbooks that are safe and useful to run repeatedly.

## 5. Create Job Templates

Job templates are saved execution definitions.

They can include:

- Playbook
- Targeting rules
- Extra vars
- Vault credential
- Schedule
- Runbook metadata

Start with one low-risk template, such as a read-only check or status-gathering playbook.

## 6. Configure Vault Credentials

Use vault credentials when templates need Ansible Vault passwords.

Vault passwords are encrypted at rest and are not returned through API responses.

## 7. Connect Monitoring

Configure Prometheus and Loki URLs if you want SLIM to show host health, alerts, and logs inside the inventory context.

Monitoring is optional. The inventory and automation features work without it.

See [Monitoring](monitoring).

## 8. Configure Backups

Before scheduling automation or making large imports, configure encrypted database backups.

Create at least one manual backup and confirm where backup files are stored.

See [Database Backups](database-backups).

## 9. Enable AI Features Deliberately

AI Ops is admin-only and should be enabled after job templates and provider settings are reviewed.

AI tools wrap existing job templates. They should not be used as a shortcut around normal template review.

See [Automation](automation) and [Security](security).

## Next Step

Continue to [Prepare for Production Use](setup-production).
