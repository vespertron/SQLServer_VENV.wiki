Before you can set your database size and growth attributes you'll need to know two things: The **size of the database** you want to start with, and how much the data is **expected to grow over time**. 
<br>
<br>
This means calculating **bytes per row** of **each table** x **count of rows**, and adding the **size of code files** like indexes, stored procedures, and system objects. This means mapping out every table, field, and expected row count before you start writing code. 
<br>
<br>
Go make some coffee and get a snack. These instructions are short, but the process is long.

---

[Database Planning](https://github.com/vespertron/SQLServer_VENV/blob/main/database/docs/database_planning.xlsx)

---
# Gather Requirements

The more databases you build, the more you'll want to tailor this initial information structure to suit your needs. Maybe you won't need all of this and it's just bloat, or maybe you need even more information than what's here. This template is just a starting point.

**Example Server Details**
- **Server Name**: [Your server name]
- **Database Name**: [Your DB name]
- **Database Owner**: [Owner]
- **Last Modified**: [Who goes there!?]
- **Modified By**: [Not I...😇]
- **Modification**: *added field: departments.cost_center_code; updated expected byte count of NVARCHAR fields*
<br>

**Example Table Details**
- **Table Name**: `[fin].[chart_of_accounts]`
- **Initial Row Count**: [30]
- **Expected Growth Rate**: [fixed]

| Field Name | Data Type | Key Relationship | Nullable | Indexing | Logic | Byte Count | Sample Data |
|--|--|--|--|--|--|--|--|
| account_id | INT | PRIMARY KEY | NOT NULL | y | | 4 ||
| account_code | NVARCHAR(20) || NOT NULL ||| 10 | 5102 |
| account_name | NVARCHAR(100) || NOT NULL ||| 50 | Salaries Expense - Sales |
| account_type | NVARCHAR(50) ||||| 25 | Expense |
| parent_account_id | INT || NULL ||| 4 | 5100 |
| is_active | BIT |||| DEFAULT1 |1 | 1 |

# Bytes to Megabytes
All of the bytes you've estimated - per record, per field, per table- will likely add up to multiple Megabytes, which is what the database's `FILEGROUPS` will be configured in. The simple calculation to translate bytes to megabytes is:
<br>
<br>
`Bytes / 1048576`
<br>
<br>
##### Explanation:
- 1 MB is equal to 1024 KB.
- 1 KB is equal to 1024 bytes.
- Therefore, 1 MB is equal to 1024 * 1024 = 1,048,576 bytes.
- By dividing the number of bytes by 1,048,576, you are converting it to megabytes. 

By documenting your database plan in this way, you've pretty much built your `CREATE TABLES` statement already. The table specification columns are meant to be ordered in a way that's easy to read for developers who are writing the SQL statements:
```sql

CREATE TABLE [finance].[chart_of_accounts] (
   [account_id]         INT            PRIMARY KEY
  ,[account_code]       NVARCHAR(20)                NOT NULL
  ,[account_name]       NVARCHAR(100)               NOT NULL
  ,[account_type]       NVARCHAR(50)
  ,[parent_account_id]  INT                         NULL
  ,[is_active]          BIT                                    DEFAULT 1
);
```
