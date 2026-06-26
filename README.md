# Cisco Configuration Backup using Ansible

This repository contains my Ansible assignment completed as part of an Ansible automation course. The assignment demonstrates how to automate the backup of Cisco IOS device configurations using Ansible.

## Assignment Objectives

- Connect to Cisco IOS devices using SSH
- Execute `show running-config`
- Capture the running configuration
- Create backup directories automatically
- Save timestamped configuration backups

## Technologies Used

- Ansible
- Cisco IOS Collection
- Cisco DevNet Sandbox
- YAML

## Repository Structure

```
05_Capstone_Project_Configuration_Backup/
├── ansible.cfg
├── inventory/
│   ├── inventory.yaml
│   ├── group_vars/
│   └── host_vars/
├── playbooks/
│   ├── capstone_project_1_config_backup.yaml
│   └── config_backups/
└── README.md
```

## Running the Assignment

```bash
ansible-playbook playbooks/capstone_project_1_config_backup.yaml
```

## Example Output

The playbook:

- Connects to the Cisco IOS device
- Captures the running configuration
- Creates a backup directory for the device
- Stores the configuration with a timestamp

Example:

```
config_backups/
└── CSR1/
    └── CSR1-config-backup-YYYY-MM-DD-HH:MM:SS
```

## Skills Demonstrated

- Ansible Inventory Management
- host_vars and group_vars
- Cisco IOS Automation
- Configuration Backup Automation
- YAML Playbooks
- SSH-based Network Automation

## Author

Vineeth Krishna