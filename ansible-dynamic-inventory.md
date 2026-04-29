# Ansible Dynamic Inventory

SLIM provides a standard Ansible dynamic inventory endpoint that returns a ready-to-use JSON inventory.

## Endpoint

```
GET /api/inventory/ansible
```

## Authentication

Three authentication methods are supported:

### 1. Bearer token (JWT)

```bash
curl -H "Authorization: Bearer <jwt-token>" https://your-host/api/inventory/ansible
```

### 2. Inventory token

Create a managed inventory API key in the admin UI, or set `ANSIBLE_INVENTORY_TOKEN` in `.env`, then send it with `X-Inventory-Token`:

```bash
curl -H "X-Inventory-Token: <token>" https://your-host/api/inventory/ansible
```

### 3. Session cookie

If you're already logged into the web UI, the httpOnly cookie is sent automatically.

## Usage with Ansible

Ansible's built-in URL inventory source does not send custom headers. Fetch the JSON inventory first, or use a wrapper script that sends `X-Inventory-Token`.

```bash
curl -fsS -H "X-Inventory-Token: <token>" https://your-host/api/inventory/ansible > inventory.json
ansible-inventory -i inventory.json --list
ansible -i inventory.json all -m ping
```

Minimal wrapper example:

```sh
#!/bin/sh
exec curl -fsS -H "X-Inventory-Token: ${SLIM_INVENTORY_TOKEN:?}" "${SLIM_URL:?}/api/inventory/ansible"
```

## Inventory structure

The endpoint returns standard Ansible JSON inventory format with:

### Groups

Hosts are automatically grouped by:

- Environment
- Role
- Host type
- VLAN
- K3s cluster
- Apps
- Status
- Datastores

### Host variables

Each host receives variables from multiple sources, merged in precedence order (lowest to highest):

1. Base hostvars from the inventory view
2. Ansible defaults (global)
3. Status field defaults
4. Role field defaults
5. App field defaults
6. Per-host status overrides
7. Per-host role overrides
8. Per-host app overrides
9. Per-host Ansible variable overrides

## CSV export

For a tabular export of the inventory:

```
GET /api/inventory/export
```

Returns a CSV file with all host data.
