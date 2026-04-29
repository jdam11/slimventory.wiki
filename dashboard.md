# Dashboard

The SLIM dashboard is the landing page after login. It now provides an operational overview of inventory health, automation activity, and infrastructure status.

## Navigation

The sidebar is organized into nested sections:

- **Overview**
  - **Dashboard** — operational home page
  - **Assistant** — admin-only AI Ops page and popup
  - **Monitoring Overview**, **Host Health**, **Service Activity**, **Log Explorer**
  - **Alert Center**, **Capacity**
- **Inventory**
  - **Inventory Overview** — the original inventory-heavy dashboard experience
  - **Hosts**, **Resources**, **Storage**, **Host Apps**
  - **Proxmox**
  - **Environments**, **Host Types**, **Host Statuses**, **VLANs**, **Roles**, **Apps**, **Datastores**, **Domains**, **K3s Clusters**
  - **Ansible Defaults**
- **Automation**
  - **Git Repos**
  - **Job Templates**
  - **Automation Runs**
  - **Vault Credentials**
- **Admin**
  - **Users**
  - **Backups**

## Home dashboard

The home dashboard at `/` is intended for fast operational awareness. It emphasizes:

- host and automation summary cards
- stale host warnings
- monitoring status and alert counts
- recent automation runs
- Proxmox sync status
- quick links into inventory and automation workflows

## AI Ops

The AI Ops workspace is available to admins from the floating assistant panel and as a full page at `/assistant`.

It includes:

- manager-routed chat that either answers directly or delegates to one specialist
- built-in specialists for monitoring, incident response, and automation
- support for additional custom specialist agents
- markdown-rendered chat responses and automatically titled conversations
- admin tabs for **Agents**, **Tools**, **Providers**, and **Settings**

Admins can edit agent system prompts, choose provider/model combinations per agent, prefill prompts with SLIM lab context, and expose selected job templates as bounded AI tools. AI-triggered execution remains limited to enabled tools that map to existing job templates.

## Monitoring

The dedicated Monitoring page at `/monitoring` focuses on:

- Prometheus backend status and target health
- derived alerting and runbook suggestions
- capacity rollups for CPU, memory, disk, and unhealthy jobs
- host CPU, memory, and root filesystem pressure from `node_exporter_os`
- Loki service-level log volume
- recent log lines with optional filtering by `service_name`

Additional monitoring routes break the view into:

- `/monitoring/alerts` — alert center with suggested runbooks and AI availability
- `/monitoring/capacity` — aggregate resource and service pressure
- `/monitoring/hosts` — host health table
- `/monitoring/services` — service activity and log volume
- `/monitoring/logs` — log explorer with default noise filtering and manual filters

## Inventory Overview

The previous inventory-centric dashboard experience is preserved as **Inventory Overview**. Use it when you want:

- the full inventory table
- free-text search and dropdown filters
- CSV and Ansible inventory exports
- inline host detail and edit workflows

The host edit experience also includes a monitoring tab that shows host metrics and filtered recent logs when the host is present in Prometheus or Loki.

## Theme

SLIM supports dark and light themes with automatic OS preference detection. Toggle the theme from the header bar. The preference is persisted in the browser.
