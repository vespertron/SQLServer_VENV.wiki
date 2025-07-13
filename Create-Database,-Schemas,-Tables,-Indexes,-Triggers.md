## Prerequisites

[Database Plan](https://github.com/vespertron/SQLServer_VENV/blob/main/database/docs/database_planning.xlsx)

# Indexes

| Criteria | Explanation | Examples |
|--|--|--|
| High selectivity | The field contains many unique values (not just a few repeated ones). | email, order_id, employee_number
| Frequently filtered | Often appears in WHERE clauses | status, is_active, change_date |
| Used in JOINs | Foreign keys or lookup fields used to relate tables | customer_id, product_id |
| Sorted or grouped | Used in ORDER BY or GROUP BY clauses | created_date, region |
| Small and fixed-length | Better for performance, avoids large data movement | INT, CHAR, BIT (vs. NVARCHAR(MAX)) |

