Core principles, practices, and configurations to ensure the security of all layers and environments.

# Repository Structure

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
│   │   └── override_firewall_rules.json
│   ├── staging/
│   │   └── override_firewall_rules.json
│   └── prod/
│       └── override_firewall_rules.json
```
# Security Design Principles
- **Least Privilege Access**: Only grant access required to perform specific duties. This is visualized in the `security/access-control-matrix.xlsx`.
- **Environmental Isolation**: Dev, staging, and production environments are fully isolated.
- **Immutable Infrastructure**: No in-place changes to production servers. All updates must go through version-controlled code. The `ci-cd/github-actions/build-and-deploy` files guide code changes through environments.
- **Auditability & Compliance**: All security changes must be tracked via pull requests and approved by at least one reviewer.
- **Defense in Depth**: We apply layered security across network, OS, database, and application layers.

# Hardening Guidelines
*Hardening refers to the process of securing a system or network by reducing its vulnerabilities and attack surface. This involves removing unnecessary software, disabling unused services, applying security patches, and configuring settings to enhance protection.*

All hosts follow documented hardening policies located in `security\hardening_guidelines.md`, which include:
- Disabling unused services
- Enabling OS-level firewall
- Applying latest patches and updates
- Securing SQL Server and virtual machines

### Risks of skipping hardening guidelines
**Risk:** *System Compromise via Default Services*
- **Example**: Leaving RDP or SMB ports open on a VM in production allows attackers to brute-force credentials or exploit known vulnerabilities (e.g., EternalBlue)
- **Impact**: Unauthorized remote access, ransomware installation, lateral movement across network.

# Firewall Rules
*A firewall is a network security device or software that monitors and controls incoming and outgoing network traffic based on predetermined security rules. It acts as a barrier between a trusted network (like a home or office network) and untrusted networks (like the internet), preventing unauthorized access and malicious activity.*

Firewall rules are enforced per environment. The base rules are defined in:
- `dev_firewall_rules.json`
- `staging_firewall_rules.json`
- `prod_firewall_rules.json`

Environment folders may contain an `override_firewall_rules.json` file if certain deviations are required (e.g., open SSH in dev).

### Risks of misconfigured firewall rules
**Risk:** *Exposed Internal Resources to the Internet*
- **Example:** A developer accidentally opens port `1433` to `0.0.0.0/0` in `prod_firewall_rules.json`.
- **Impact:** SQL Server is publicly accessible, inviting brute-force attacks, SQL injection attempts, or database dumps.

# SIEM & Monitoring
We use **[Azure Sentinel](https://learn.microsoft.com/en-us/azure/sentinel/overview?tabs=defender-portal)** as a centralized **Security Information & Event Management** system to: 
- Aggregate logs across all environments
- Monitor for suspicious activity
- Alert on anomalies in real-time
- Support compliance reporting and forensic analysis

### 

# Components
### Access Control

### Password Policy Enforcement

### Operating System Hardening

### SQL Server Hardening

### Virtual Machine Hardening

### Network Hardening

### Logging & Auditing

### Incident Response

# Who Cares?
- **Security Engineer / Security Architect:** Defines and audits policies
- **DevOps Engineer / Infrastructure Engineer:** Implements firewalls, access, and monitoring
- **Database Administrator (DBA):** Secures data systems and applies SQL Server hardening
- **Compliance Officer / Auditor:** Assures the quality of policy enforcement and risk mitigation practices
- **Developers (especially full-stack and backend):** Understand what they can/cannot access and why
- **Engineering Managers / Tech Leads:** Provides governance, onboarding, and risk oversight
<br>
<br>

![Trojan Horse](https://cdn2.picryl.com/photo/2016/12/31/the-trojan-horse-15cfe8-1024.jpg)