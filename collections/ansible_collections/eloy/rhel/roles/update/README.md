Eloy.Rhel Update Role
=====================

Prints a caller-provided version label and upgrades installed packages using
DNF. The version is informational; it does not pin package versions.

Requirements
------------

The managed host must be a RHEL-compatible system with DNF available. The role
requires privilege escalation to update packages.

Role Arguments
--------------

| Argument | Type | Required | Description |
| --- | --- | --- | --- |
| `version` | string | Yes | Version label printed before the package upgrade. |

Example Playbook
----------------

```yaml
---
- name: Update RHEL hosts
  hosts: rhel_servers
  become: true
  roles:
    - role: eloy.rhel.update
      version: "2025.01"
```

The package operation is equivalent to upgrading all installed packages with
DNF (`dnf up`).
