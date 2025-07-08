Before you can set your database size and growth attributes you'll need to know two things: The **size of the database** you want to start with, and how much the data is **expected to grow over time**. 
<br>
<br>
This means calculating **bytes per row** of **each table** x **count of rows**, and adding the **size of code files** like indexes, stored procedures, and system objects. This means mapping out every table, field, and expected row count before you start writing code. 
<br>
<br>
Go make some coffee and get a snack...


