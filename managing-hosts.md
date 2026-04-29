# Managing Hosts

Hosts are the central entity in SLIM. Each host represents a VM, container, or physical machine in your infrastructure.

## Host fields

| Field | Description |
|-------|-------------|
| ID | Proxmox VMID (if synced) or a manually assigned ID |
| Name | Hostname |
| IPv4 | IP address |
| MAC | MAC address |
| Environment | Deployment environment (e.g., production, staging) |
| Host Type | VM, container, physical, etc. |
| VLAN | Network VLAN assignment |
| Roles | One or more roles, priority-ordered (drag to reorder); lower priority number = higher precedence |
| Status | Operational status |
| Domain (internal) | Internal DNS domain |
| Domain (external) | External DNS domain |
| K3s Cluster | Kubernetes cluster membership (optional) |
| Proxmox Node | Node name if synced from Proxmox |
| Notes | Free-text notes |

## Multi-role hosts

Hosts support multiple roles simultaneously with a priority ordering that controls variable precedence.

- **Adding roles** — use the Roles field on the host form to select one or more roles from the dropdown
- **Priority ordering** — roles are displayed as a drag-to-reorder list; drag items up or down to change priority
- **Priority number** — lower numbers mean higher precedence; the role with the lowest priority number "wins" when two roles define the same variable
- **Conflict resolution** — role fields are applied in priority order from highest to lowest, so the highest-priority role's values take effect
- **Interaction with defaults** — host-assigned roles always override global default roles and host-type-level roles; see [Custom Fields](custom-fields) for the full precedence chain

### Bulk role assignment — Role Matrix

For assigning roles across many hosts at once, use the **Role Matrix** page (`Inventory > Role Matrix`). It shows a grid with all hosts as rows and all roles as columns. Click any cell to toggle the assignment for that host/role pair. See [Lookup Tables](lookup-tables.-#role-matrix) for details.

## Creating a host

1. Navigate to **Hosts** in the sidebar
2. Click **Create** (admin only)
3. Fill in the required fields — environment, host type, VLAN, and at least one role must be populated in their respective lookup tables first
4. Optionally add additional roles and drag them into priority order
5. Click **Save**

## Editing a host

Click the edit action on any host row to modify its fields. Only admin users can edit.

## Deleting a host

Click the delete action and confirm. For Proxmox-synced hosts, you can use **Recycle** (`POST /api/hosts/{id}/recycle`) to delete the host and re-queue it from Proxmox for fresh promotion.

## Related data

Each host can have:

- **Resources** — CPU sockets, cores, and RAM (see Host Resources page)
- **Storage** — one or more disk entries with purpose, datastore, and size (see Host Storage page)
- **Apps** — applications assigned to the host (see Host Apps page)
- **Custom field overrides** — per-host values for app fields, role fields, and status fields
- **Ansible variable overrides** — per-host Ansible hostvars

## Filtering and pagination

The hosts table supports server-side pagination. Use the table controls to navigate through large inventories.
