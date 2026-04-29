# Lookup Tables

Lookup tables define the categories and reference data used throughout SLIM. Each table provides a standard set of CRUD operations accessible from the sidebar.

## Available lookup tables

| Table | Key Fields | Description |
|-------|------------|-------------|
| **Environments** | name | Deployment environments (e.g., production, staging, development) |
| **Host Types** | name | Types of hosts (VM, LXC container, physical, etc.) |
| **Host Statuses** | name | Operational statuses (active, decommissioned, maintenance, etc.) |
| **VLANs** | name, vlan_id, subnet | Network VLAN definitions with optional subnet and description |
| **Roles** | name, description | Server roles (webserver, database, cache, DNS, etc.) |
| **Apps** | name, description | Applications and services deployed on hosts |
| **Datastores** | name, description | Storage pools and datastores |
| **Domains** | name | DNS domain names (used for internal/external host domains) |
| **K3s Clusters** | name, environment | Kubernetes clusters, each linked to an environment |

## Usage

1. Navigate to the desired lookup table in the sidebar
2. **Create** — click the create button and fill in the fields (admin only)
3. **Edit** — click the edit action on a row to modify (admin only)
4. **Delete** — click delete and confirm. Deletion will fail if the entry is referenced by existing hosts

## Roles

Each role can have **Role Fields** — arbitrary key-value variables exported as Ansible hostvars for any host assigned that role. Role fields support per-host overrides and can be marked as secrets for encrypted storage.

Roles can also be **bulk-imported from an Ansible-type git repo**. Use the **Import Roles** button on any ansible-type git repo (Automation > Git Repos) to discover roles from the repo's `roles/` directory. See [Automation](automation) for details.

## Host Types

Host Types now support two additional capabilities accessible via buttons on the Host Types page:

- **Roles** — assign an ordered list of roles to a host type; these roles apply to all hosts of that type and override global default roles but can be overridden by roles assigned directly to individual hosts
- **Fields** — define custom fields per host type, similar to app/role fields, exported as Ansible hostvars for all hosts of that type

Drag-to-reorder priority applies to host-type roles the same way it does for host-assigned roles.

## Role Matrix

The **Role Matrix** page (`Inventory > Role Matrix`) provides a spreadsheet-style grid for bulk-managing host/role assignments across your entire inventory at once.

- Rows are hosts; columns are roles
- Each cell shows whether the role is assigned and the current priority number
- **Assign** — click an empty cell to add the role to that host (admin only)
- **Remove** — click an assigned cell (highlighted) to remove the assignment (admin only)
- **Filter** — use the search inputs to narrow rows and columns to a subset of hosts and roles
- Priority is auto-incremented for new assignments; use the individual host edit form for fine-grained priority reordering

The matrix is read-only for non-admin users; admins see toggle controls.

## Global Default Roles

Admins can define a baseline ordered list of roles that applies to all hosts via **Admin > Global Default Roles**. This is useful for site-wide variables that should be present on every host.

Precedence (lowest to highest): global default roles → host-type roles → host-assigned roles. See [Custom Fields](custom-fields) for the full variable precedence chain.

## Why lookup tables matter

Hosts reference lookup tables via foreign keys. Before creating a host, the relevant environments, host types, VLANs, and roles must already exist. This enforces data consistency and enables grouping in the Ansible inventory output.
