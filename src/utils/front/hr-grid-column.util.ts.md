# SQL Query Update Report for `hr-grid-column.util.ts`

## Summary
The transition from MySQL 5.7 to 8.0 introduces several changes that may affect the SQL queries within the TypeScript code. The following report identifies the failing queries and provides solutions to update them accordingly.

---

## 1. **Query: `selectByDisplayPatternNo`**
### Problem
In MySQL 8.0, stricter SQL modes can lead to issues with queries that involve NULL comparisons or unindexed columns, especially in the context of joins and where clauses. If the column `display_pattern_no` is not indexed, performance may degrade.

### Mocked Example
```sql
select 
    *
from 
    hr_grid_column
where 
    office_no = :officeNo
    and grid_name = :grid
    and display_pattern_no = :displayPatternNo
order by 
    col_order
```

### Solution
1. **Add Indexing**: Ensure that `display_pattern_no`, `office_no`, and `grid_name` are indexed to improve query performance.
2. **Modify SQL Mode**: If using strict SQL modes, ensure that the application logic handles NULL values correctly.

### Updated Query
No changes to the query syntax are necessary, but consider adding indexes in the database:
```sql
CREATE INDEX idx_display_pattern ON hr_grid_column (display_pattern_no);
```

---

## 2. **Query: `selectDefault`**
### Problem
Similar to the previous query, this query's performance may be impacted if `office_no` and `grid_name` are not indexed. Additionally, NULL handling may differ due to SQL modes.

### Mocked Example
```sql
select 
    *
from 
    hr_grid_column
where 
    office_no = :officeNo
    and grid_name = :grid
    and display_pattern_no is null
order by 
    col_order
```

### Solution
1. **Add Indexing**: Ensure indexing on `office_no` and `grid_name`.
2. **NULL Handling**: Ensure that application logic can handle cases where `display_pattern_no` is NULL.

### Updated Query
No changes to the query syntax are necessary, but consider adding indexes:
```sql
CREATE INDEX idx_default ON hr_grid_column (office_no, grid_name);
```

---

## 3. **Query: `selectColumn`**
### Problem
This query may also suffer from performance issues if the filtering columns (`office_no`, `grid_name`, and `col_binding`) are not indexed. 

### Mocked Example
```sql
select 
    *
from 
    hr_grid_column
where 
    office_no = :officeNo
    and grid_name = :grid
    and col_binding = :binding
```

### Solution
1. **Add Indexing**: Ensure that `office_no`, `grid_name`, and `col_binding` are indexed for better performance.

### Updated Query
No changes to the query syntax are necessary, but consider adding indexes:
```sql
CREATE INDEX idx_col_binding ON hr_grid_column (office_no, grid_name, col_binding);
```

---

## 4. **Query: `update`**
### Problem
The `update` query may fail if the primary key or indexed column `hr_grid_column_no` is not properly handled, particularly in the context of strict SQL modes.

### Mocked Example
```sql
HrGridColumn.update(values, {
    where: {
        hr_grid_column_no: hr_grid_column_no,
    },
    transaction: t
})
```

### Solution
1. **Ensure Primary Key Exists**: Confirm that `hr_grid_column_no` is a primary key and properly indexed.
2. **SQL Modes**: Adjust your SQL mode settings to accommodate any changes in behavior.

### Updated Query
No changes to the query syntax are necessary.

---

## Conclusion
The code primarily needs attention in terms of indexing to ensure optimal performance and compatibility with MySQL 8.0. Adjustments to SQL modes may also be required, depending on the application's behavior with NULL values. Implementing these changes will help ensure that the queries function correctly in the new database version.