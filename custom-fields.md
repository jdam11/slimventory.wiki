# Custom Fields

Custom fields let you define arbitrary key-value metadata that gets attached to hosts and exported as Ansible hostvars.

## Field types

SLIM supports the following categories of custom fields:

| Type | Defined On | Override Table | Description |
|------|-----------|----------------|-------------|
| **App Fields** | Per application | Host App Fields | Variables specific to an app (e.g., `port`, `config_path`) |
| **Role Fields** | Per role | Host Role Fields | Variables specific to a role (e.g., `listen_port` for webservers) |
| **Host-Type Fields** | Per host type | — | Variables that apply to all hosts of a given type (no per-host override table; set at the type level) |
| **Status Fields** | Per status | Host Status Fields | Variables specific to a status (e.g., `maintenance_reason`) |

## How fields work

1. **Define a field** on an app, role, or status with a name and default value
2. The default value applies to all hosts with that app/role/status
3. **Override per host** by setting a host-specific value in the corresponding override table
4. Fields are exported as Ansible hostvars in the dynamic inventory

## Field precedence

When multiple fields define the same variable name, the following precedence applies (lowest to highest):

1. Base hostvars (from inventory view)
2. Global default role fields
3. Host-type fields
4. Host-type role fields
5. Host-assigned role fields (priority-sorted; lowest priority number wins on conflicts)
6. App field defaults
7. Per-host status overrides
8. Per-host role overrides
9. Per-host app overrides
10. Per-host Ansible variable overrides

Host-type role fields work the same as host-assigned role fields but are defined at the host-type level and apply to every host of that type. Host-assigned roles always have higher precedence than host-type roles and global default roles.

## Secret fields

Fields can be marked as secrets. Secret field values are encrypted at rest using Fernet symmetric encryption. See [Field Encryption](field-encryption) for details.

## Ansible defaults

The **Ansible Defaults** table defines global variables that apply to all hosts. These serve as baseline hostvars and can be overridden by any of the field types above.
