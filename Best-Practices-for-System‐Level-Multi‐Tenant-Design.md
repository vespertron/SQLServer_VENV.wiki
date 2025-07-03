# What
### System Level

### Multi-Tenant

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