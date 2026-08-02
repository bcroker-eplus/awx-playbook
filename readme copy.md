# Password Rotation Playbook

## Overview

This Ansible playbook automates the rotation of device passwords across network infrastructure using Keeper Security's password management system. It provides a secure, standardized approach to password management with automatic generation, device updates, and centralized record keeping.

## Functionality

The playbook performs the following operations:

1. **Device Authentication**: Retrieves current credentials from Keeper Security Manager for device access
2. **Password Generation**: Creates secure 14-character password using configurable complexity requirements
3. **Password Rotation**: Updates passwords on target devices using device-specific roles
4. **Record Synchronization**: Updates the Keeper Security vault with new credentials upon successful device updates

## Security Features

- **No Logging**: Sensitive operations are protected with `no_log: True` to prevent credential exposure in logs
- **Secure Retrieval**: Current passwords are dynamically retrieved from Keeper Security Manager using UIDs
- **Conditional Updates**: Keeper records are only updated after successful device password changes
- **Strong Password Policy**: Generated passwords enforce complexity requirements (uppercase, lowercase, digits)

## Configuration

### Ansible CFG , redact Keeper output

```yaml

[defaults]
stdout_callback = keepersecurity.keeper_secrets_manager.keeper_redact
```

### Password Generation Parameters in pb-rotation

- **Length**: 14 characters
- **Character Sets**: 
  - Uppercase letters: Enabled
  - Lowercase letters: Enabled
  - Digits: Enabled
  - Symbols: Disabled (for device compatibility)

### Required Variables  (defined in inventory)

- `uid`: Unique identifier for each device's Keeper record
- `ansible_group`: Device type/vendor group for role selection

## Dependencies

### Ansible Collections
- `keepersecurity.keeper_secrets_manager`

### Device Roles
- `{{ ansible_group }}/rotation`: Device-specific password rotation logic

### Variables
- `Keeper_config`: base64 keeper API string

## Usage

Execute the playbook against your inventory:

```bash
ansible-playbook -i inventory pb-rotation.yml --extra_vars "keeper_config={base64string} radius_user=username radius_password=password"
```

