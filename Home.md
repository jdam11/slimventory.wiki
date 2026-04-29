<p align="center">
  <img src="https://raw.githubusercontent.com/jdam11/slimventory/main/frontend/public/logo.svg" alt="SLIM — Simple Lab Inventory Manager" width="420">
</p>

# SLIM — Simple Lab Inventory Manager

SLIM is a self-hosted inventory and operations workspace for homelabs and small infrastructure teams. It gives you one place to track hosts, VLANs, roles, applications, Proxmox resources, Ansible inventory, automation jobs, monitoring context, and operational notes.

This wiki is written for two audiences:

- **Users and operators** who need to find hosts, understand what runs where, inspect monitoring context, and run approved automation.
- **Admins** who install SLIM, model the environment, manage credentials, configure integrations, and control write access.

## What SLIM Is For

Use SLIM as the source of truth for your lab or small infrastructure environment.

A healthy SLIM setup usually answers these questions quickly:

- What hosts exist, what environment are they in, and what are their IPs?
- Which VLAN, host type, status, roles, apps, domains, and storage belong to a host?
- What variables will Ansible receive for a host, and where did each value come from?
- Which Proxmox VMs or containers have been discovered but still need review?
- Which playbooks and job templates are approved for repeatable operations?
- What recent monitoring, alert, log, or automation context is attached to an asset?

SLIM is not meant to be only a spreadsheet replacement. It is intended to connect inventory, automation, and operations so your environment can be documented and acted on from the same model.

## First Setup Path

Start here if this is a new install.

Use the guided setup sequence:

1. [Setup Guide](setup-overview)
2. [Install and Start SLIM](setup-install)
3. [First Login and Admin Checklist](setup-first-login)
4. [Build Your Inventory Model](setup-inventory-model)
5. [Add Hosts and Review Inventory](setup-hosts)
6. [Set Up Automation and Integrations](setup-automation)
7. [Prepare for Production Use](setup-production)

The setup guide is written as a walkthrough. The reference pages below are still available when you need deeper details.

## How Users Should Work In SLIM

Most users start from the dashboard or inventory pages.

- Use **Dashboard** and **Inventory Overview** to find hosts, spot missing metadata, and jump into host detail. See [Dashboard](dashboard).
- Use **Hosts** when you need the canonical record for a VM, container, or physical machine. See [Managing Hosts](managing-hosts).
- Use **Inventory Explorer** when you need to understand effective Ansible variables and why a value was chosen.
- Use **Role Matrix** when reviewing which roles are assigned across many hosts.
- Use **Monitoring** to correlate hosts with Prometheus/Loki data without leaving the inventory context. See [Monitoring](monitoring).
- Use **Playbook Runs** and job template history to review automation outcomes.

Read-only users can inspect most operational data but cannot change inventory, credentials, automation templates, backups, AI settings, or admin configuration.

## How Admins Should Build The Model

Admins should think about SLIM as a layered model.

1. **Environments** divide systems by purpose or lifecycle, such as production, staging, lab, or management.
2. **VLANs and domains** describe network placement.
3. **Host types** describe the kind of asset, such as VM, LXC, physical node, NAS, Kubernetes node, or network appliance.
4. **Roles** describe what the host does, such as reverse proxy, database, DNS, monitoring, worker, storage, or control plane.
5. **Apps** describe workloads running on hosts or clusters.
6. **Statuses** describe operational state, such as active, maintenance, pending, retired, or broken.
7. **Custom fields** attach reusable variables to those layers.

This layered model is what makes the Ansible inventory useful. A host can inherit defaults from global Ansible variables, status fields, global roles, host-type defaults, host-type roles, assigned roles, apps, and host-specific overrides. Use [Inventory Explorer](ansible-dynamic-inventory) when you need to validate the final result.

## Common Workflows

| Goal | Where to Start |
|------|----------------|
| Install SLIM for the first time | [Installation](installation) |
| Configure environment variables | [Configuration](configuration) |
| Add lookup values before adding hosts | [Lookup Tables](lookup-tables) |
| Create and maintain hosts | [Managing Hosts](managing-hosts) |
| Sync VMs and containers from Proxmox | [Proxmox Integration](proxmox-integration) |
| Review discovered Proxmox assets | [Proxmox Pending Hosts](proxmox-pending-hosts) |
| Export Ansible inventory | [Ansible Dynamic Inventory](ansible-dynamic-inventory) |
| Import roles and discover playbooks | [Automation](automation) |
| Configure encrypted backups | [Database Backups](database-backups) |
| Review hardening requirements | [Security](security) |
| Use the REST API | [API Overview](api-overview) |

## Suggested First Inventory

If you are unsure how to start, build a small slice first:

- One environment, such as `lab`
- Two VLANs, such as `management` and `services`
- Three host types, such as `vm`, `lxc`, and `physical`
- A few roles, such as `dns`, `reverse_proxy`, `monitoring`, and `database`
- A few statuses, such as `active`, `maintenance`, and `retired`
- Five to ten hosts that you know well

After that slice looks correct, connect Proxmox, promote pending hosts, and add automation templates.

## Admin Checklist Before Sharing With Users

- [ ] Strong `SECRET_KEY`, database passwords, and bootstrap passwords are configured.
- [ ] `SECURE_COOKIES=true` is set when running behind HTTPS.
- [ ] `CORS_ORIGINS` and `TRUSTED_PROXIES` match your deployment.
- [ ] Default lookup tables are populated enough for users to create valid hosts.
- [ ] Read-only and admin accounts are reviewed.
- [ ] Proxmox, monitoring, Git, vault, and AI integrations are enabled only if needed.
- [ ] Backups are configured and at least one restore path has been reviewed.
- [ ] Inventory API keys are managed from the admin UI instead of sharing personal sessions.

## Wiki Map

### Getting Started

- [Setup Guide](setup-overview)
- [Install and Start SLIM](setup-install)
- [First Login and Admin Checklist](setup-first-login)
- [Build Your Inventory Model](setup-inventory-model)
- [Add Hosts and Review Inventory](setup-hosts)
- [Set Up Automation and Integrations](setup-automation)
- [Prepare for Production Use](setup-production)
- [Installation](installation)
- [Configuration](configuration)
- [Default Users](default-users)

### Daily Use

- [Dashboard](dashboard)
- [Managing Hosts](managing-hosts)
- [Lookup Tables](lookup-tables)
- [Custom Fields](custom-fields)
- [Monitoring](monitoring)

### Automation And Integrations

- [Automation](automation)
- [Ansible Dynamic Inventory](ansible-dynamic-inventory)
- [Proxmox Integration](proxmox-integration)
- [Proxmox Pending Hosts](proxmox-pending-hosts)

### Administration

- [Field Encryption](field-encryption)
- [Database Backups](database-backups)
- [Security](security)

### Reference

- [API Overview](api-overview)
- [API Endpoints](api-endpoints)
- [Architecture Overview](architecture-overview)
- [Database Schema](database-schema)
- [Project Structure](project-structure)
- [Development Guide](development-guide)
