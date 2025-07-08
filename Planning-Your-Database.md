Before you can set your database size and growth attributes you'll need to know two things: The **size of the database** you want to start with, and how much the data is **expected to grow over time**. 
<br>
<br>
This means calculating **bytes per row** of **each table** x **count of rows**, and adding the **size of code files** like indexes, stored procedures, and system objects. This means mapping out every table, field, and expected row count before you start writing code. 
<br>
<br>
Go make some coffee and get a snack...

---

[Database Planning](https://github.com/vespertron/SQLServer_VENV/blob/main/database/docs/database_planning.xlsx)

---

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
- **Initial Row Count**: 30
- **Expected Growth Rate**: fixed

| Field Name | Data Type | Key Relationship | Nullable | Indexing | Logic | Byte Count | Sample Data |
|--|--|--|--|--|--|--|--|
| account_id | INT | PRIMARY KEY | NOT NULL | y | | 4 ||
| account_code | NVARCHAR(20) || NOT NULL ||| 10 | 5102 |
| account_name | NVARCHAR(100) || NOT NULL ||| 50 | Salaries Expense - Sales |
| account_type | NVARCHAR(50) ||||| 25 | Expense |
| parent_account_id | INT || NULL ||| 4 | 5100 |
| is_active | BIT |||| DEFAULT1 |1 | 1 |

