
# Designing a SQL Server Filegroup Strategy

A **filegroup** is a logical container for one or more data files which allows for improved performance and scalability. Every database has a required **Primary filegroup**, which holds system tables and metadata. Secondary filegroups are optional but useful for isolating user data, indexes, or large objects.

---

## Step 1: Estimate Initial Data Volume

**For existing databases:**
- Entire DB: `EXEC sp_spaceused;`
- Specific table: `EXEC sp_spaceused 'dbo.TableName';`
- All tables: `EXEC sp_MSforeachtable 'EXEC sp_spaceused [?]';`

**For new databases:**
- Estimate rows per table.
- Multiply by average row size (sum of column byte sizes).
- Add 30% for index and storage overhead.

**Example:**  
10000 rows × 112 bytes × 1.3 ≈ 1.4MB

---

## Step 2: Determine File Settings

Ask these five questions:

1. **How large is your initial data, and how fast will it grow?**  
   - Set initial `SIZE` to 1.25–1.5x expected size.

2. **What type of disk is used?**  
   - SSDs: tolerate smaller `FILEGROWTH` (256–512MB).  
   - HDDs: prefer larger growths (512MB–1GB) to reduce fragmentation.

3. **Can you tolerate growth-related pauses?**  
   - If not, preallocate larger `SIZE` and use fixed `FILEGROWTH`.

4. **Do you want to cap growth?**  
   - Set `MAXSIZE` conservatively for dev/test. Leave `UNLIMITED` for prod (with monitoring).

5. **Are you monitoring space usage?**  
   - No alerts? Use cautious growth settings and MAXSIZE limits.

---

## Step 3: Create the Database

```sql
CREATE DATABASE MyDB
ON PRIMARY (
    NAME = 'MyDB_Primary',
    FILENAME = 'D:\Data\MyDB_Primary.mdf',
    SIZE = 500MB,
    MAXSIZE = 2GB,
    FILEGROWTH = 100MB
)
```

---

## Step 4: Add Secondary Filegroups (Optional)

Use separate drives and group objects logically:

```sql
ALTER DATABASE MyDB ADD FILEGROUP UserData;
ALTER DATABASE MyDB
ADD FILE (
    NAME = 'MyDB_UserData',
    FILENAME = 'E:\Data\MyDB_UserData.ndf',
    SIZE = 2GB,
    MAXSIZE = 10GB,
    FILEGROWTH = 500MB
) TO FILEGROUP UserData;
```

**Other use cases:**
- **Index** filegroup: isolate non-clustered indexes.
- **LOB** filegroup: for large objects like VARBINARY(MAX).
- **Archive** filegroup: for partitioned or historical data.

Assign objects using `ON [FilegroupName]` when creating tables or indexes.

# Resources
- [Database Size & Growth Strategy](https://github.com/vespertron/SQLServer_VENV/wiki/Database-Size-&-Growth-Strategy)
