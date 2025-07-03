Task details and status can be viewed on this [Trello Board](https://trello.com/b/RnV4u78D/sql-server-system-database-administration)


***




# Phase 1: Virtualization Foundation
*Goal: Provision secure, scalable infrastructure for DB and app environments.*

1. Choose Hypervisor & Provision Hosts
2. Create VM Naming Standards & Templates
3. Set Up Storage Pools & Disk Provisioning
4. Design Virtual Network Topology (VLANs, bridges)
5. Configure Firewalls, Access Rules, & Isolation
6. Harden Hypervisor + Snapshot Policy + Admin Controls
7. Deploy Base VMs (Windows/Linux) for DB environments
8. Document and Version-Control Infrastructure


***


# Phase 2: Database Design and Administration
*Goal: Architect high-performance, secure, and scalable databases inside your VMs.*

9. Create Primary/Secondary Filegroups
10. Define Collation, Containment, and Language Settings
11. Write and Version create_databases.sql, create_tables.sql
12. Design Schema, Index Strategy, and Naming Conventions
13. Implement RBAC, Stored Procedures, and Access Matrix
14. Set Up Encryption (TDE, backups)
15. Configure Backups: Full, Diff, Log + Replication


***


# Phase 3: Data Integration & CI/CD
*Goal: Automate DB lifecycle, monitoring, and data movement.*

16. Design ETL Pipelines + Validation Rules
17. Implement Logging for ETL and Job Failures
18. Create CI/CD Files (YAML for build/deploy of SQL + infra)
19. Test Backup/Restore, Snapshot, and Failover Plans
20. Document Monitoring and Performance Baselines


***


# Tip for Parallelizing
*Things that can be done while setting up virtualization (like external storage or VLAN signoff):*

- Start mocking up schema designs and ERDs
- Write standalone stored procedures
- Draft CI/CD YAMLs using dummy targets and variables


***


# Resources
* [LI Learning: SQL Server 2022 Administration](https://www.linkedin.com/learning/sql-server-2022-administration)
* [LI Learning: Getting Started with Azure](https://www.linkedin.com/learning/getting-started-with-microsoft-azure-by-microsoft-press/create-a-virtual-machine)