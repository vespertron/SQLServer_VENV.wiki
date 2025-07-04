When designing enterprise-grade systems, especially for platforms serving *multiple departments, subsidiaries, or clients*, it's crucial to differentiate **System-Level functionality** from **Multi-Tenant architecture**. Understanding this distinction helps in building scalable, secure, and maintainable systems that serve the whole organization while maintaining data isolation and compliance.

# System-Level

## What is "System-Level"?

System-level refers to **functionality that supports or governs the entire system**, as opposed to individual business units like HR, Accounting, or IT. These features are the “plumbing” of the application — often invisible to users, but critical to keep everything running reliably and securely.

##### Examples of System-Level Features:
- **User access control** – Who can log in, what they can do
- **Logging and error handling** – Capturing exceptions and system activity for traceability
- **Data archiving** – Offloading infrequently accessed data for performance or compliance
- **Health monitoring** – System uptime, error rates, load metrics
- **Job scheduling** – Background processing and maintenance tasks
- **Cross-module auditing** – End-to-end visibility across functions
- **Environment configuration** – Dev/stage/prod settings, feature flags, and secrets management

These components form the backbone of a resilient platform. They don’t belong to a single business process—they apply to *all of them.*

# Multi-Tenant Architecture
**Multi-tenant architecture** means that **multiple organizations (tenants)** share the same system infrastructure, but their data and access are strictly isolated. This is a common pattern in:
- SaaS platforms serving multiple customers
- Franchises with location-specific operations
- Corporate holdings with multiple subsidiaries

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