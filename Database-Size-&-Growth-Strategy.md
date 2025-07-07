# Use case: Setting Up Filegroups
[CREATE DATABASE: Designing a Filegroup Strategy](https://github.com/vespertron/SQLServer_VENV/wiki/Designing-a-Filegroup-Strategy)

# To get the current data volume of an existing database

- To get the size of the **entire database**: `EXEC sp_spaceused;`
- To get the size of a **specific table**: `EXEC sp_spaceused 'dbo.YourTableName';`
- For all **user tables**: `EXEC sp_MSforeachtable 'EXEC sp_spaceused [?]';`
- For a detailed query to get **space used per table**, use `sys.dm_db_partition_stats` + `sys.allocation_units`:
```
SELECT 
    t.name AS TableName,
    SUM(a.total_pages) * 8 / 1024 AS TotalMB,
    SUM(a.used_pages) * 8 / 1024 AS UsedMB,
    SUM(a.data_pages) * 8 / 1024 AS DataMB
FROM 
    sys.tables t
INNER JOIN      
    sys.indexes i ON t.object_id = i.object_id
INNER JOIN 
    sys.partitions p ON i.object_id = p.object_id AND i.index_id = p.index_id
INNER JOIN 
    sys.allocation_units a ON p.partition_id = a.container_id
GROUP BY 
    t.name
ORDER BY 
    DataMB DESC;

```

# To estimate the volume of data during planning

1. **Row count**: Estimate how many rows each table will have initially and per year.
2. **Row size**: Add up the byte size of each column in the row.

**Example**
```
Customer table:
- ID (INT) = 4 bytes
- Name (VARCHAR(100)) = ~50 bytes avg
- Email (VARCHAR(100)) = ~50 bytes avg
- CreatedDate (DATETIME) = 8 bytes

Total row size ≈ 112 bytes

10,000 customers = 112 * 10,000 = ~1.1 MB (plus index overhead)
```
Add 20-30% for indexing and overhead: `Estimated size = Raw row size x number of rows x 1.3`

# Accounting for overhead and indexes

- Clustered index ~= 1.2x table size
- Non-clustered indexes ~= 0.1x to 0.5x table size each
- LOB data (like VARCHAR(MAX), XML) stored separately in most cases

# Data Volume Estimation Template

| Table Name | Column Name | Data Type | Estimated Bytes per Row | Estimated Rows | Total Data (Bytes) | **Total Data (MB)** |
|--|--|--|--|--|--|--|
| Customers | CustomerID | INT | 4 | 10000 | 40000 | **0.038147** |
| Customers | Name | VARCHAR(100) | 50 | 10000 | 500000 | **0.476837** |
| Customers | Email | VARCHAR(100) | 50 | 10000 | 500000 | **0.476837** |
| Customers | CreatedDate | DATETIME | 8 | 10000 | 80000 | **0.076294** |

# Creating Filegroups