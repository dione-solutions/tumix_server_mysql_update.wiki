# SQL Query Update Report for TypeScript Code

The TypeScript code provided contains SQL logic that may not be compatible with MySQL version 8.0 after an upgrade from version 5.7. Below is a report detailing the failing queries, explanations of the issues, and suggested updates to ensure compatibility with MySQL 8.0.

## 1. Use of `$` for Binding Variables

### Problem
The use of the `$` prefix for binding variables in SQL queries is not supported in MySQL 8.0. This was previously valid in certain contexts but has been deprecated.

### Example
```sql
AND a.request_supplier_no = $agreement_no
```

### Suggested Update
Replace `$` with `:`, which is the standard way to bind variables in Sequelize:
```sql
AND a.request_supplier_no = :agreement_no
```

### Updated Code
```ts
WHERE agreement.agreement_no = :agreement_no
```

## 2. Use of `IFNULL` Function

### Problem
The `IFNULL` function is still valid in MySQL 8.0, but it is recommended to use `COALESCE` for better compatibility and readability. 

### Example
```sql
IFNULL(a.fare_amount, 0)
```

### Suggested Update
Replace `IFNULL` with `COALESCE`:
```sql
COALESCE(a.fare_amount, 0)
```

### Updated Code
```ts
COALESCE(a.fare_amount, 0) + COALESCE(a.charge_amount, 0)
```

## 3. Literal Limits in Queries

### Problem
Using a very high number in the `LIMIT` clause (e.g., `10000000000`) can lead to performance issues. MySQL 8.0 has optimizations that can handle larger data sets efficiently without requiring such extreme limits.

### Example
```sql
LIMIT 10000000000
```

### Suggested Update
Remove the excessive limit or replace it with a more reasonable value, or just use `LIMIT ALL` if you want to retrieve all results.

### Updated Code
```ts
LIMIT :limit
```

## 4. Use of `NOW()` in Conditions

### Problem
While `NOW()` is still supported, it is advisable to use `CURRENT_TIMESTAMP` for clarity and to avoid any potential issues with time zone settings.

### Example
```sql
AND (a.deletedAt IS NULL OR a.deletedAt > NOW())
```

### Suggested Update
Use `CURRENT_TIMESTAMP` instead:
```sql
AND (a.deletedAt IS NULL OR a.deletedAt > CURRENT_TIMESTAMP)
```

### Updated Code
```ts
AND (a.deletedAt IS NULL OR a.deletedAt > CURRENT_TIMESTAMP)
```

## 5. Use of `ROUND` Without Specifying Precision

### Problem
The `ROUND` function without a precision argument may lead to different results based on the settings of MySQL 8.0.

### Example
```sql
ROUND(SUM(...))
```

### Suggested Update
Specify the precision explicitly:
```sql
ROUND(SUM(...), 2)
```

### Updated Code
```ts
ROUND(SUM(...), 2)
```

## 6. Handling of `NULL` Values in Joins

### Problem
MySQL 8.0 enforces stricter checks on joins, particularly when it comes to handling `NULL` values. Ensure that conditions account for potential `NULL` values.

### Example
```sql
LEFT JOIN cargo AS c ON c.cargo_no = cn.cargo_no AND c.deletedAt IS NULL
```

### Suggested Update
Make sure to handle `NULL` values appropriately in the join conditions:
```sql
LEFT JOIN cargo AS c ON c.cargo_no = cn.cargo_no AND c.deletedAt IS NULL AND c.cargo_no IS NOT NULL
```

### Updated Code
```ts
LEFT JOIN cargo AS c ON c.cargo_no = cn.cargo_no AND c.deletedAt IS NULL AND c.cargo_no IS NOT NULL
```

## Summary of Changes
1. Replace `$` with `:`.
2. Use `COALESCE` instead of `IFNULL`.
3. Remove excessive limits in `LIMIT` clauses.
4. Use `CURRENT_TIMESTAMP` instead of `NOW()`.
5. Specify precision in `ROUND` functions.
6. Handle `NULL` values appropriately in joins.

By implementing these changes, the SQL queries in the TypeScript code should work correctly with MySQL version 8.0, ensuring compatibility and improved performance.