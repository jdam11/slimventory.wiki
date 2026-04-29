# Build Your Inventory Model

This page walks through the lookup tables and naming decisions that should exist before adding many hosts.

## Why This Comes First

Hosts reference lookup tables. Creating lookup tables first keeps the inventory consistent and makes Ansible inventory groups useful from day one.

## 1. Create Environments

Use environments for lifecycle or operational boundaries.

Examples:

- `lab`
- `production`
- `staging`
- `management`
- `dmz`

Keep the list short. If every host has a different environment, the field loses value.

## 2. Create VLANs

Use VLANs to describe network placement.

Suggested fields:

- VLAN ID
- Subnet
- Description

Examples:

| VLAN ID | Description |
|---------|-------------|
| 10 | management |
| 20 | services |
| 30 | storage |
| 40 | guest |

## 3. Create Host Types

Host types describe what kind of asset a host is.

Examples:

- `vm`
- `lxc`
- `physical`
- `nas`
- `network`
- `k3s_node`

Host types can also have default roles and fields. Use this when every host of that type should inherit the same behavior.

## 4. Create Roles

Roles describe what a host does.

Examples:

- `dns`
- `database`
- `reverse_proxy`
- `monitoring`
- `worker`
- `storage`
- `control_plane`

A host can have multiple roles. Role priority controls which role wins if multiple roles define the same variable.

## 5. Create Statuses

Statuses describe operational state.

Examples:

- `active`
- `maintenance`
- `pending`
- `retired`
- `broken`

Statuses can carry fields too. For example, a `maintenance` status can expose a `maintenance_reason` field.

## 6. Create Apps

Apps describe workloads or services.

Examples:

- `nginx`
- `postgres`
- `grafana`
- `prometheus`
- `home-assistant`

Apps can have fields such as ports, paths, compose project names, or service URLs.

## 7. Add Custom Fields Carefully

Custom fields become Ansible host variables. Start with fields you know you need:

- Role fields for role-specific defaults
- App fields for app-specific variables
- Host-type fields for defaults shared by all hosts of one type
- Status fields for operational metadata
- Ansible defaults for global variables

Mark secrets as secret fields so values are encrypted and masked.

See [Custom Fields](custom-fields) and [Field Encryption](field-encryption).

## First Model Checklist

- [ ] At least one environment exists.
- [ ] Required VLANs exist.
- [ ] Required host types exist.
- [ ] At least one role exists.
- [ ] Useful statuses exist.
- [ ] Apps are created for workloads you want to track.
- [ ] Secret-bearing fields are marked as secrets.

## Next Step

Continue to [Add Hosts and Review Inventory](setup-hosts).
