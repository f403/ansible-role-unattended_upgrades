# unattended_upgrades role

Configures unattended security upgrades on Debian-based systems. The role writes a single
APT config file at `/etc/apt/apt.conf.d/51unattended-upgrades` to avoid clobbering the
package-managed `50unattended-upgrades`.

## Role variables

- `perform_reboot` (default: `true`): Allow unattended-upgrades to reboot automatically.
- `reboot_with_users` (default: `true`): Allow reboot even if users are logged in.
- `reboot_time` (default: `"01:00"`): Time for scheduled reboot.

## Example

```yaml
- hosts: servers
  become: true
  roles:
    - role: unattended_upgrades
      vars:
        perform_reboot: true
        reboot_with_users: false
        reboot_time: "02:30"
```
