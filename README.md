# Ansible Role: dhcpd

## Description

Manage ISC DHCP Server for network IP address assignment and network booting. This role configures dhcp-server with automatic system user management and flexible configuration options for PXE boot environments.

## Requirements

- Ansible 2.9+

## Dependencies

None

## OS Platforms

- AlmaLinux 8+
- RockyLinux 8+

## Example Playbook

```yaml
- hosts: dhcp_servers
  become: true
  roles:
    - dhcpd
```

## Role Variables

### dhcpd_debug: (default: false)

Enable debug output for troubleshooting.

```yaml
dhcpd_debug: false
```

### dhcpd_package_ensure: (default: 'present')

State of the DHCP server package.

```yaml
dhcpd_package_ensure: 'present'
```

### dhcpd_service_config: (default: see below)

Service configuration for DHCP server.

```yaml
dhcpd_service_config:
  - name: 'dhcpd.service'
    state: 'started'
    enabled: true
```

### dhcpd_config_options: (default: {})

DHCP configuration options for dhcpd.conf file. When empty, a minimal subnet configuration is generated automatically.

```yaml
dhcpd_config_options: {}
```

### dhcpd_sysconfig_options: (default: {})

Custom sysconfig options for DHCP server environment variables.

```yaml
dhcpd_sysconfig_options: {}
```

## Example vars

Basic DHCP server setup:

```yaml
dhcpd_package_ensure: 'present'
dhcpd_config_options: {}
```

Custom DHCP configuration with specific options:

```yaml
dhcpd_config_options:
  - 'option domain-name "example.com";'
  - 'option domain-name-servers 8.8.8.8, 8.8.4.4;'
  - 'default-lease-time 3600;'
  - 'max-lease-time 86400;'
  - 'authoritative;'
  - ''
  - 'subnet 192.168.1.0 netmask 255.255.255.0 {'
  - '  range 192.168.1.100 192.168.1.200;'
  - '  option routers 192.168.1.1;'
  - '}'
```

Custom sysconfig options:

```yaml
dhcpd_sysconfig_options:
  DHCPDARGS: "eth0"
  OPTIONS: "-cf /etc/dhcp/dhcpd.conf -user dhcpd -group dhcpd"
```

## Usage Examples

### Basic DHCP Server Setup

```yaml
- hosts: dhcp_servers
  become: true
  vars:
    dhcpd_config_options:
      - 'option domain-name "local.domain";'
      - 'default-lease-time 3600;'
      - 'authoritative;'
      - 'subnet 192.168.1.0 netmask 255.255.255.0 {'
      - '  range 192.168.1.100 192.168.1.200;'
      - '  option routers 192.168.1.1;'
      - '}'
  roles:
    - dhcpd
```

### PXE Boot Environment

```yaml
- hosts: pxe_servers
  become: true
  vars:
    dhcpd_debug: true
    dhcpd_config_options:
      - '# PXE Boot Configuration'
      - 'option domain-name "pxe.local";'
      - 'default-lease-time 600;'
      - 'authoritative;'
      - 'option arch code 93 = unsigned integer 16;'
      - 'next-server 192.168.1.10;'
      - 'subnet 192.168.1.0 netmask 255.255.255.0 {'
      - '  range 192.168.1.100 192.168.1.200;'
      - '  option routers 192.168.1.1;'
      - '  if option arch = 00:07 {'
      - '    filename "grub/BOOTX64.EFI";'
      - '  } else {'
      - '    filename "pxelinux.0";'
      - '  }'
      - '}'
  roles:
    - dhcpd
```

## Handlers

The role includes the following handlers:

- `Reload systemd daemon`: Reloads systemd daemon configuration.
- `Restart service`: Restarts the DHCP server service.

## Notes

- This role automatically creates dhcpd system user and group
- When dhcpd_config_options is empty, a minimal configuration is generated using detected network settings
- The role manages both dhcpd.conf and sysconfig files
- Data directory (/var/lib/dhcpd) is automatically created with proper permissions
- Ensure firewall allows UDP port 67 for DHCP operations

## License

This role is under the MIT License. See the LICENSE file for the full license text.
