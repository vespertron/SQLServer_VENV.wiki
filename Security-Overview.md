# Overview

# File Structure

```plaintext
/repo-root/
├── security/
│   ├── hardening_guidelines.md
│   ├── encryption_policy.md
│   ├── password_policy.md
│   ├── incident_response_plan.md
│   ├── prod_firewall_rules.json
│   ├── staging_firewall_rules.json
│   └── dev_firewall_rules.json
├── environments/    # Could be in /infrastructure/terraform
│   ├── dev/
│   │   ├── vm_setup.sh
│   │   ├── sql_config.ini
│   │   └── override_firewall_rules.json
│   ├── staging/
│   │   ├── vm_setup.sh
│   │   └── override_firewall_rules.json
│   └── prod/
│       ├── vm_setup.sh
│       └── override_firewall_rules.json
```
# Components
## Access Control

## Password Policy Enforcement

## Operating System Hardening

## SQL Server Hardening

## Virtual Machine Hardening

## Network Hardening

## Logging & Auditing

## Incident Response

