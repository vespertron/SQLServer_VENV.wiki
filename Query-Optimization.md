# Quick Reference: Query Optimization
_For CentralServicesDB (Shared Services Platform)_

---

## General Best Practices

| Technique | Description |
|----------|-------------|
| **Use SELECT only required columns** | Avoid `SELECT *` to reduce I/O and improve performance. |
| **Use WHERE clauses early** | Filter early to reduce dataset size before joins or aggregations. |
| **Use appropriate JOINs** | Prefer `INNER JOIN` over `LEFT JOIN` unless NULLs are expected. |
| **Avoid functions on indexed columns** | e.g., avoid `WHERE YEAR(HireDate) = 2024` — use `HireDate BETWEEN` instead. |
| **Leverage sargable predicates** | Ensure WHERE clauses allow the optimizer to **Seek**, not **Scan**. |
| **Avoid implicit conversions** | e.g., comparing `INT` to `VARCHAR` can bypass indexes. |

---

## Common Query Patterns and Tips

### HR: Find employees by subsidiary and department
```sql
SELECT FirstName
      ,LastName
FROM HR_Employees
WHERE SubsidiaryID = 101 
  AND Department = 'Sales';
```

Uses composite index: `IX_HR_Employees_Subsidiary_Department`

### IT: Lookup employee’s assigned assets
```sql
SELECT AssetType
      ,PurchaseDate
FROM IT.IT_Assets
WHERE SubsidiaryID = 101 
  AND AssignedToEmployeeID = 2003;
```

Uses composite index: IX_IT_Assets_Employee_Subsidiary

### Finance: Time-based ledger analysis
```sql
SELECT AccountCode
      ,Amount
FROM Finance_Ledger
WHERE SubsidiaryID = 101
  AND EntryDate BETWEEN '2025-01-01' AND '2025-06-30';
```

Uses: `IX_Finance_Ledger_Subsidiary_EntryDate`

### Legal: Active contracts lookup
```sql
SELECT ContractName
      ,StartDate
      ,EndDate
FROM Legal_Contracts
WHERE SubsidiaryID = 102
  AND Status = 'Active';
```

Uses: `IX_Legal_Contracts_Subsidiary_Status`

### Credit: Identify high-risk subsidiaries with high limits
```sql
SELECT SubsidiaryID
      ,CreditLimit
FROM Credit_Scores
WHERE RiskLevel = 'High' 
  AND CreditLimit > 1000000;
```

Uses: `IX_Credit_Scores_Risk_CreditLimit`

---

## Query Tuning Techniques

| Area | Tactic |
|----------|-------------|
| **Joins** | Use indexed columns for joining (`SubsidiaryID`, `EmployeeID`) |
| **Temp Tables vs CTEs** | Use temp tables for reuse/multi-step filters, CTEs for readability |
| **Execution Plan** | Use SSMS "Actual Execution Plan" to diagnose scans vs seeks |
| **Index Hints** | Only use `WITH (INDEX(...))` if  you're sure the optimizer is wrong |
| **Statistics** | Keep up to date using `UPDATE STATISTICS` for accurate cardinality |

---

## Security & Governance
- Always **filter by** `SubsidiaryID` when querying shared tables
- Use **row-level-security** for queries in BI/reporting tools
- Log all queries accessing `Governance_AccessLogs` or `HR_Employees` for compliance

---

## Useful SQL Server Commands
```sql
-- See missing index recommendations
SELECT *
FROM sys.dm_db_missing_index_details;

-- Check execution stats for recent queries
SELECT TOP 10 *
FROM sys.dm_exec_query_stats
ORDER BY total_worker_time DESC;

-- Force update statistics (use sparingly)
UPDATE STATISTICS HR_Employees;
```

![train on tracks](https://images.stockcake.com/public/1/1/8/11890e0f-9899-4533-bf93-245f5359ae8a/misty-rail-morning-stockcake.jpg)