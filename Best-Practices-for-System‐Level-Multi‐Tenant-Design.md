# What
### System Level
What is "System-Level"?
System-level refers to functionality that supports or governs the entire system as a whole, rather than individual business domains like HR, Accounting, or IT.

##### Examples of System-Level Features:
- User access control
- Logging and error handling
- Data archiving
- Health monitoring
- Job scheduling
- Cross-module auditing
- Environment configuration (e.g., dev/stage/prod separation)

### Multi-Tenant
Multi-tenant architecture means multiple "tenants" (or perhaps subsidiary companies) use the same system and database infrastructure, but their data and access are isolated.

This is common for:
- SaaS platforms
- Franchises
- Corporate holding structures (such as a parent company that provides centralized services to subsidiaries)

##### Key Characteristics
| Feature | Example |
|---|---|
| **Logical separation** | Each subsidiary has a SubsidiaryID |
| **Shared schemas** | One `Employee` table with tenant column |
| **Row-level security** | Users only see their own tenant's data |
| **Centralized services** | HR, IT, Reporting -- shared across all |

# When

# How

# Cheat Sheet

| Practice | Why It Matters |
|---|---|
| Include `SubsidiaryID` in every table | Enables filtering, partitioning, and security |
| Use views to enforce tenant filtering | `CREATE VIEW vw_Employee AS SELECT * FROM Employee WHERE SubsidiaryID = SUSER_SNAME() |
| Encrypt and anonymize PII | Especially across tenant boundaries |
| Apply row-level security or app-layer filtering | Prevent tenant data leaks |
| Build reusable SPs with `SubsidiaryID` | Keeps logic DRY and scalable |