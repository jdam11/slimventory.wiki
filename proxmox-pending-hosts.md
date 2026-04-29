# Proxmox Pending Hosts

When SLIM syncs VMs from Proxmox but can't automatically assign all required fields, the hosts are queued as **pending** for manual review.

## When hosts become pending

A synced VM is queued as pending when:

- No default environment, host type, VLAN, or role is configured (via `PROXMOX_DEFAULT_*` env vars)
- The corresponding lookup tables are empty
- Required foreign key fields can't be resolved

## Reviewing pending hosts

Navigate to the **Proxmox** page and open the **Pending Hosts** tab, or use the API:

```bash
GET /api/proxmox/pending
```

Each pending host shows the raw data from Proxmox (VMID, name, IP, MAC, node, etc.).

## Promoting a pending host

1. Fill in the required fields (environment, host type, VLAN, role) using the edit form
2. Click **Promote** to create a real host entry

API:

```bash
# Update fields
PATCH /api/proxmox/pending/{id}

# Promote to host
POST /api/proxmox/pending/{id}/promote
```

### Bulk operations

```bash
# Promote multiple
POST /api/proxmox/pending/bulk-promote

# Dismiss multiple
POST /api/proxmox/pending/bulk-dismiss
```

## Automatic cleanup

When a subsequent sync auto-creates a host (because default FK values are now configured), any corresponding pending entry for that VMID is automatically removed. This prevents stale pending entries from accumulating after defaults are set up.

## Dismissing pending hosts

If a VM shouldn't be in the inventory, dismiss it:

```bash
DELETE /api/proxmox/pending/{id}
```

Dismissed hosts may reappear on the next sync unless removed from Proxmox.

## Recycling hosts

For hosts that are already in the inventory but need a fresh sync, use the recycle endpoint:

```bash
POST /api/hosts/{id}/recycle
```

This deletes the host and re-queues the VM data from Proxmox for review.
