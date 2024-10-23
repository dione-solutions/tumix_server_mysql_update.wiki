# SQL Query Migration Report: Updating to MySQL 8.0

This report identifies SQL queries in the provided TypeScript code that may fail due to the upgrade from MySQL 5.7 to MySQL 8.0. It outlines the problems and provides mock examples and solutions to update the queries.

## 1. **Use of `now()` in Conditions**

### Problem
MySQL 8.0 has introduced stricter handling of `NOW()`, `CURRENT_TIMESTAMP`, and `CURRENT_DATE`. In previous versions, the use of `NOW()` in conditions with `NULL` checks might have allowed some flexibility.

### Example Query
```sql
AND ( tl.deletedAt > now() OR tl.deletedAt IS NULL )
```

### Solution
Replace `now()` with `CURRENT_TIMESTAMP` for clarity and consistency. 
```sql
AND ( tl.deletedAt > CURRENT_TIMESTAMP OR tl.deletedAt IS NULL )
```

---

## 2. **String Comparison with NULL Handling**

### Problem
MySQL 8.0 enforces stricter null handling in comparisons. Expressions that rely on implicit conversions may lead to unexpected results.

### Example Query
```sql
AND c1.chip_area = 1
AND c1.chip_type IN ( 11,12,13,14,15,16 )
```

### Solution
Ensure that the columns are explicitly checked for NULL values before comparison.
```sql
AND c1.chip_area IS NOT NULL AND c1.chip_area = 1
AND c1.chip_type IS NOT NULL AND c1.chip_type IN ( 11,12,13,14,15,16 )
```

---

## 3. **Use of `IFNULL` in Aggregations**

### Problem
MySQL 8.0 has improved the handling of NULLs in aggregate functions. The `IFNULL` function may behave unexpectedly if the underlying data types are not compatible.

### Example Query
```sql
( IFNULL( a23.fare_amount, 0 ) + IFNULL( a23.charge_amount, 0 ) ) AS amount_D2
```

### Solution
Use `COALESCE` for better compatibility and readability.
```sql
( COALESCE( a23.fare_amount, 0 ) + COALESCE( a23.charge_amount, 0 ) ) AS amount_D2
```

---

## 4. **Deprecated SQL Syntax**

### Problem
Certain SQL syntax that was permissible in MySQL 5.7 may be deprecated or removed in MySQL 8.0.

### Example Query
```sql
SELECT * FROM table_name WHERE column_name = "value"
```

### Solution
Always use backticks for identifiers and single quotes for string literals:
```sql
SELECT * FROM `table_name` WHERE `column_name` = 'value'
```

---

## 5. **Handling JSON Functions**

### Problem
If the database uses JSON functions, the behavior of `JSON_UNQUOTE` and other JSON functions may have changed.

### Example Query
```sql
SELECT JSON_UNQUOTE(column_name) FROM table_name
```

### Solution
Ensure that the JSON data is accessed correctly according to MySQL 8.0 specifications.
```sql
SELECT JSON_UNQUOTE(JSON_EXTRACT(column_name, '$.key')) FROM table_name
```

---

## 6. **Ordering with NULLs**

### Problem
MySQL 8.0 has changed the default ordering of NULL values in `ORDER BY` clauses.

### Example Query
```sql
ORDER BY column_name ASC
```

### Solution
Explicitly define how NULLs should be sorted.
```sql
ORDER BY column_name ASC NULLS LAST
```

---

## Conclusion

The migration from MySQL 5.7 to 8.0 introduces changes that may affect existing queries. The adjustments outlined in this report, including replacing deprecated functions, clarifying NULL handling, and modifying syntax, will help ensure compatibility with the new version. 

It is essential to test each updated query in a staging environment before deploying to production to ensure that the changes work as expected.