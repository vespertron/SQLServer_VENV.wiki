# Query Optimization Cheat Sheet  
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
SELECT FirstName, LastName
FROM HR_Employees
WHERE SubsidiaryID = 101 AND Department = 'Sales';
```

Uses composite index: `IX_HR_Employees_Subsidiary_Department`

### IT: Lookup employee’s assigned assets
```sql
SELECT AssetType, PurchaseDate
FROM IT_Assets
WHERE AssignedToEmployeeID = 2003 AND SubsidiaryID = 101;
```

Uses composite index: IX_IT_Assets_Employee_Subsidiary


