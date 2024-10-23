# Report on SQL Queries Failing After MySQL Upgrade from 5.7 to 8.0

This report identifies the SQL queries in the provided TypeScript code that are likely to fail due to changes in MySQL 8.0. Each query includes a description of the problem, a mocked example, and recommendations for how to update it to work with the new database version.

## 1. Use of `NOW()` in Update Queries

### Problem
In MySQL 8.0, the use of `NOW()` is still valid; however, if there are issues related to the context in which it is used (like being in a trigger or a stored procedure), it might cause problems. Additionally, if you're using strict SQL mode, date functions may behave differently.

### Example
```sql
SET os.updatedAt = NOW()
```

### Recommendation
Make sure that the context of using `NOW()` is appropriate. If this is causing issues in your application, you can also consider using `CURRENT_TIMESTAMP` as an alternative.

### Updated Query
```sql
SET os.updatedAt = CURRENT_TIMESTAMP
```

---

## 2. Use of `$` for Binding Parameters

### Problem
In MySQL 8.0, the `$` syntax for binding parameters is not universally supported. Instead, you should use the named parameter syntax (`:paramName`) consistently across your queries.

### Example
```sql
where 
    vws.office_no = $office_no
```

### Recommendation
Change the binding parameters to use the colon (`:`) syntax for all queries.

### Updated Query
```sql
where 
    vws.office_no = :office_no
```

---

## 3. Use of `INNER JOIN` Syntax in Update Queries

### Problem
The `INNER JOIN` syntax in update queries remains valid, but MySQL 8.0 has introduced stricter checks on the syntax. Ensure that the tables referenced in the `UPDATE` statement are properly qualified and that the join conditions are correct.

### Example
```sql
UPDATE variable_work_schedule AS vws
INNER JOIN (
    SELECT
        ...
) AS tbl
SET
    vws.daily_work_no = tbl.base_daily_work_no
```

### Recommendation
Ensure the join conditions are correct and that all tables are properly referenced.

### Updated Query
```sql
UPDATE variable_work_schedule vws
INNER JOIN (
    SELECT
        ...
) tbl ON ...
SET
    vws.daily_work_no = tbl.base_daily_work_no
```

---

## 4. Handling of `NULL` Values in Conditions

### Problem
MySQL 8.0 has stricter handling of `NULL` values in conditions. Ensure that conditions that check for `NULL` values are properly defined.

### Example
```sql
AND dw.deletedAt IS NULL
```

### Recommendation
Use the `IS NOT NULL` condition appropriately and ensure that your logic considers `NULL` values correctly.

### Updated Query
```sql
AND dw.deletedAt IS NULL
```
*(This remains valid, but ensure that your logic around NULL handling is correct in all cases.)*

---

## 5. Use of `ORDER BY` with Non-Aggregate Columns

### Problem
In MySQL 8.0, there may be stricter requirements for `ORDER BY` clauses in subqueries. Ensure that you are not trying to order by columns that are not part of the select list.

### Example
```sql
ORDER BY name, work_time, daily_work_no asc
```

### Recommendation
Make sure all columns in the `ORDER BY` clause are present in the select list or remove unnecessary columns.

### Updated Query
```sql
ORDER BY name, work_time, daily_work_no ASC
```
*(This remains valid, but check for the context in which it is used.)*

---

## Conclusion

The queries in the provided code should be reviewed for the above-mentioned issues after upgrading to MySQL 8.0. Most importantly, ensure that parameter binding is consistent, and review the context of each SQL function and join syntax. Testing each query individually after modifications will help confirm that they work correctly in the new database environment.