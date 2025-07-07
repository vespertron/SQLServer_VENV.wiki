A **filegroup** is a logical container that groups data files together as a way to organize and manage database files. This allows for better performance and easier administration.

# Goals of a Filegroup Strategy
- **Performance**: Parallel I/O by spreading data across multiple disks.
- **Manageability**: Isolate heavy tables or partitions.
- **Scalability**: Future-proofing for growing data volumes.
- **Availability**: Faster recovery for partial restore scenarios.
- **Compliance**: Isolate data for regulatory purposes.

# Primary Filegroup (Required)
The **primary filegroup** contains startup information for the database, and points to other files in the database. Every database has a primary data file, or `.mdf`.

### Recommendations for Size and Growth:
SQL Server files can grow automatically from their originally specified size. When you define a file, you can specify a specific growth increment. Every time the file is filled, it increases its size by the growth increment. If there are multiple files in a filegroup, they won't autogrow until all the files are full.

Each file can also have a maximum size specified. If a maximum size isn't specified, the file can continue to grow until it has used all available space on the disk. This feature is especially useful when SQL Server is used as a database embedded in an application where the user doesn't have convenient access to a system administrator. The user can let the files autogrow as required to reduce the administrative burden of monitoring free space in the database and manually allocating additional space.

**Example Setup:**
```
CREATE DATABASE MyDB
ON PRIMARY (
    NAME = 'MyDB_Primary',
    FILENAME = 'D:\Data\MyDB_Primary.mdf',
    SIZE = 500MB,
    MAXSIZE = 2GB,
    FILEGROWTH = 100MB
)
```

# Secondary Filegroups (Optional, but Recommended)
Design these based on workload, performance needs, and logical grouping of objects.
### 1. UserData Filegroup
- **Purpose**: Store large user tables and indexes.
- **Use When**: You want to isolate data from system objects for easier maintenance.
-- **Storage**: Use separate, fast drives.
```
ALTER DATABASE MyDB
ADD FILEGROUP UserData;
ALTER DATABASE MyDB
ADD FILE (
    NAME = 'MyDB_UserData',
    FILENAME = 'E:\Data\MyDB_UserData.ndf',
    SIZE = 2GB,
    MAXSIZE = 10GB,
    FILEGROWTH = 500MB
) TO FILEGROUP UserData;
```
### 2. Index Filegroup
- Purpose: Separate non-clustered indexes from table data to improve I/O concurrency.
- Use When: Index maintenance or performance tuning is needed.

### 3. LOB Data Filegroup
- Purpose: Store large object data (VARCHAR(MAX), VARBINARY(MAX), XML).
- Use When: You have large document or image storage needs.

### 4. Archive or Historical Filegroup
- Purpose: Store infrequently accessed data.
- Use When: Implementing partitioning, archival strategies.

**Object Assignment Example**
```
CREATE DATABASE MyDB
ON PRIMARY (
    NAME = 'MyDB_Primary',
    FILENAME = 'D:\Data\MyDB_Primary.mdf',
    SIZE = 500MB,
    MAXSIZE = 2GB,
    FILEGROWTH = 100MB
)
```
## Best Practices

| Consideration | Best Practice |
|--|--|
| File Growth | Use fixed sizes and growth increments to avoid fragmentation. |
| Drives | Use separate physical disks or mount points for each filegroup. |
| TempDB | Not part of this strategy, but should also be split across disks. |
| Backups | You can restore by filegroup, useful for large data warehouses. |
| Partitioning | Combine with partitioned tables for enterprise-scale databases. |
| Documentation | Document which objects belong to which filegroups for maintainability. |

## Resources
- [Microsoft: Database files and filegroups](https://learn.microsoft.com/en-us/sql/relational-databases/databases/database-files-and-filegroups?view=sql-server-ver17)
- [Microsoft: Pages and Extents Architecture Guide](https://learn.microsoft.com/en-us/sql/relational-databases/pages-and-extents-architecture-guide?view=sql-server-ver17)
- [Microsoft: Manage the size of the transaction log file](https://learn.microsoft.com/en-us/sql/relational-databases/logs/manage-the-size-of-the-transaction-log-file?view=sql-server-ver17#Recommendations)