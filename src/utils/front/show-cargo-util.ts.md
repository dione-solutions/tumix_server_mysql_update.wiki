# Report on SQL Query Failures after MySQL Upgrade from 5.7 to 8.0

The following report outlines the potential issues with the SQL queries in the provided TypeScript code after upgrading from MySQL version 5.7 to 8.0. Each section describes the problem, provides a mocked example, and suggests an update to make the query compatible with the new version.

## 1. JSON Data Type Handling

### Problem
MySQL 8.0 introduces stricter handling of JSON data types. If any of the columns used in the query are of JSON type, the queries need to be updated to properly handle JSON values.

### Example
If a column in the `agreement` table is of JSON type and the query attempts to compare it with a non-JSON value, it will fail.

### Suggested Update
Ensure that any comparisons with JSON types are done using appropriate JSON functions. For example:

```sql
WHERE JSON_UNQUOTE(json_column) = 'some_value'
```

## 2. Use of `NOW()` in Subqueries

### Problem
In MySQL 8.0, the use of `NOW()` in subqueries may lead to unexpected results if the context of the subquery is not clear. This can lead to performance issues or incorrect results.

### Example
The query:
```sql
AND (cn.deletedAt IS NULL OR cn.deletedAt > NOW())
```
may cause issues if `deletedAt` is a timestamp.

### Suggested Update
Use `CURRENT_TIMESTAMP` instead of `NOW()` for clarity, or consider defining a variable at the start of the query:

```sql
SET @current_time = CURRENT_TIMESTAMP;
```

Then use `@current_time` in the query.

## 3. `IFNULL` vs `COALESCE`

### Problem
While `IFNULL` is still supported in MySQL 8.0, it is recommended to use `COALESCE` for better readability and standard compliance.

### Example
The current use of `IFNULL`:
```sql
IFNULL(ag.fare_amount, 0)
```

### Suggested Update
Replace `IFNULL` with `COALESCE`:

```sql
COALESCE(ag.fare_amount, 0)
```

## 4. Date Functions

### Problem
The `DATE_FORMAT` function can behave differently based on the SQL mode. Ensure that the date comparisons are done in a compatible manner.

### Example
The current query:
```sql
AND DATE_FORMAT(sc.start_datetime,'%Y-%m-%d') = $start_datetime
```

### Suggested Update
Instead of formatting dates for comparison, use direct date comparisons:

```sql
AND sc.start_datetime = STR_TO_DATE($start_datetime, '%Y-%m-%d')
```

## 5. Handling of `deletedAt` Columns

### Problem
The handling of `deletedAt` columns is critical after the upgrade as it may affect soft deletes.

### Example
The current query condition:
```sql
AND (sc.deletedAt IS NULL OR sc.deletedAt > NOW())
```

### Suggested Update
Make sure that the logic for soft deletes aligns with the new behavior in MySQL 8.0, and consider using a common table expression (CTE) if necessary for clarity.

```sql
WITH ActiveContracts AS (
  SELECT * FROM shipping_contract WHERE deletedAt IS NULL OR deletedAt > CURRENT_TIMESTAMP
)
SELECT * FROM ActiveContracts
WHERE ...
```

## Conclusion

The SQL queries in the provided TypeScript code may encounter issues after the upgrade to MySQL 8.0 due to stricter handling of JSON data, date functions, and other SQL standards. The suggested updates aim to address these issues and ensure compatibility with the new version.

Before deploying these changes, it's essential to test the updated queries in a staging environment to verify their correctness and performance.