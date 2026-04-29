# Setup Guide

This guide walks through setting up SLIM from a user's point of view: install the app, build the first inventory model, add hosts, connect integrations, and prepare the system for other users.

Follow these pages in order for a first deployment:

1. [Install and Start SLIM](setup-install)
2. [First Login and Admin Checklist](setup-first-login)
3. [Build Your Inventory Model](setup-inventory-model)
4. [Add Hosts and Review Inventory](setup-hosts)
5. [Set Up Automation and Integrations](setup-automation)
6. [Prepare for Production Use](setup-production)

Use the rest of the wiki as reference once the initial setup is complete.

## What You Are Building

SLIM works best when you model your infrastructure in layers:

- **Environments** describe where a system belongs, such as lab, production, staging, or management.
- **VLANs and domains** describe network placement.
- **Host types** describe what kind of asset it is, such as VM, LXC, physical node, NAS, or network appliance.
- **Roles** describe what the host does, such as DNS, database, reverse proxy, monitoring, worker, or storage.
- **Apps** describe workloads running on hosts or clusters.
- **Statuses** describe operational state, such as active, maintenance, pending, retired, or broken.
- **Custom fields** attach reusable metadata and Ansible variables to those layers.

The result is an inventory that can be searched by humans, exported to Ansible, used by automation templates, and correlated with monitoring context.

## Recommended First Milestone

For the first pass, avoid modeling everything at once. Build a small but complete slice:

- 1 environment
- 2 VLANs
- 3 host types
- 5 roles
- 3 statuses
- 5 to 10 hosts
- 1 Ansible inventory export
- 1 database backup

After this works, expand the model and connect Proxmox, monitoring, Git repos, and automation jobs.

## Roles During Setup

**Admins** should perform install, configuration, lookup table design, integrations, backups, and credential setup.

**Users/operators** should validate that they can find hosts, understand host details, inspect variable lineage, and run or review approved automation.

## Where To Go Next

Start with [Install and Start SLIM](setup-install).
