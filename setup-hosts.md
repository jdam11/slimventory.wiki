# Add Hosts and Review Inventory

This page walks through adding hosts and validating that the inventory model works.

## 1. Add The First Host Manually

Go to **Hosts** and create one well-known host.

Fill in:

- ID
- Name
- IPv4
- Environment
- Host type
- VLAN
- One or more roles
- Status

Add notes if they help other users understand the host.

## 2. Add Related Host Data

After the host exists, add related data where useful:

- CPU and RAM under host resources
- Disk entries under host storage
- Apps assigned to the host
- Domains
- Per-host field overrides
- Ansible variable overrides

Do not add every possible field immediately. Add enough data to make the host useful.

## 3. Review The Host Detail View

Open the host from the dashboard or hosts table and confirm users can answer:

- What is this host?
- Where is it located on the network?
- What roles and apps does it serve?
- What status is it in?
- What notes or operational context are attached?

## 4. Use Inventory Explorer

Use Inventory Explorer to inspect effective host variables.

Check:

- Base host variables are present.
- Role and app variables appear as expected.
- Secret values are masked in the UI.
- Overrides win where expected.
- Variable lineage explains where values came from.

This is the best way to confirm that your model will produce useful Ansible inventory.

## 5. Add More Hosts

Once the first host looks correct, add a few more manually or import from Proxmox.

For Proxmox:

1. Configure credentials.
2. Run sync.
3. Review pending hosts.
4. Promote only the hosts you are ready to track.

See [Proxmox Integration](proxmox-integration) and [Proxmox Pending Hosts](proxmox-pending-hosts).

## 6. Use Role Matrix For Bulk Assignments

Use **Inventory > Role Matrix** when many hosts need role updates.

- Rows are hosts.
- Columns are roles.
- Admins can click cells to assign or remove roles.
- Read-only users can inspect the matrix without changing it.

## Validation Checklist

- [ ] Users can find hosts by name and context.
- [ ] Required host relationships are populated.
- [ ] Role assignments make sense.
- [ ] Inventory Explorer shows expected variables.
- [ ] Secrets are masked.
- [ ] Read-only users cannot edit records.

## Next Step

Continue to [Set Up Automation and Integrations](setup-automation).
