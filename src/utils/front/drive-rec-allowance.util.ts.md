# SQL Query Compatibility Report for MySQL 8.0 Migration

This report identifies potential issues in the provided TypeScript code when transitioning from MySQL version 5.7 to 8.0. Each identified issue is accompanied by an explanation, a mocked example, and suggested fixes.

## 1. Use of Deprecated SQL Functions

### Issue
MySQL 8.0 has deprecated certain SQL functions and methods. For instance, the `DATE_FORMAT` function is still available, but its usage may lead to unexpected behavior if not carefully handled with the new SQL modes.

### Affected Queries
```sql
sequelize.where(sequelize.fn('DATE_FORMAT', sequelize.col('driving_date'), '%Y%m%d'), { [Op.between] : [DateUtil.format(fromDate, 'YYYYMMDD'), DateUtil.format(toDate, 'YYYYMMDD')]})
```

### Mocked Example
If `driving_date` is a `DATETIME` type, using `DATE_FORMAT` might yield different results under strict mode.

### Suggested Fix
Consider using `CAST` or `TIMESTAMPDIFF` to ensure compatibility:
```ts
sequelize.where(sequelize.fn('CAST', sequelize.col('driving_date') AS DATE), { [Op.between] : [fromDate, toDate] })
```

## 2. Use of `IF()` and `DATE_FORMAT()`

### Issue
The use of conditional logic with `IF()` in the SQL query may cause issues when mixed with date formatting. MySQL 8.0 has stricter rules regarding date comparisons.

### Affected Queries
```sql
if(dayofmonth(driving_date) <= :attendanceDeadline, date_format(driving_date, '%Y/%m'), date_format(date_add(driving_date, interval 1 month), '%Y/%m'))
```

### Mocked Example
The conditional check may fail if `driving_date` is not in the expected format.

### Suggested Fix
Use `CASE` instead of `IF()` for better compatibility:
```sql
CASE 
    WHEN dayofmonth(driving_date) <= :attendanceDeadline 
    THEN date_format(driving_date, '%Y/%m') 
    ELSE date_format(date_add(driving_date, interval 1 month), '%Y/%m') 
END as driving_month
```

## 3. Handling of JSON Data Types

### Issue
MySQL 8.0 introduces stricter validation for JSON data types. If any of the columns being queried are JSON, ensure that the data being passed conforms to the expected structure.

### Affected Queries
This may not be directly visible in the provided code but should be checked in the `DriveRecAllowance` model and its queries.

### Mocked Example
If a JSON column is expected in a query:
```sql
SELECT * FROM drive_rec_allowance WHERE JSON_UNQUOTE(JSON_EXTRACT(column_name, '$.key')) = :value
```

### Suggested Fix
Ensure that any data being inserted or queried against JSON columns is validated before the query is executed.

## 4. Use of `REPLACE` and `IN()` with Large Arrays

### Issue
Using `IN()` with large arrays may cause performance degradation in MySQL 8.0 due to changes in query optimization.

### Affected Queries
```sql
allowance_position in(:allowancePositions)
```

### Mocked Example
If `allowancePositions` contains a large number of entries, it may lead to performance issues.

### Suggested Fix
Consider using a temporary table to insert the values and then join against that table.
```sql
CREATE TEMPORARY TABLE temp_allowance_positions (position INT);
INSERT INTO temp_allowance_positions (position) VALUES (:allowancePositions);
SELECT * FROM drive_rec_allowance WHERE allowance_position IN (SELECT position FROM temp_allowance_positions);
```

## 5. Use of `force: true` in Delete Operations

### Issue
The `force: true` option used in delete operations suggests a physical delete. Ensure that this is intended, as it may cause issues with foreign key constraints in MySQL 8.0.

### Affected Queries
```ts
DriveRecAllowance.destroy({
    where: { /* conditions */ },
    force: true,
})
```

### Mocked Example
If there are foreign key constraints, this could lead to errors if related records exist.

### Suggested Fix
Consider using soft deletes or ensuring that related records are handled appropriately:
```ts
DriveRecAllowance.destroy({
    where: { /* conditions */ },
    // remove force: true, or handle related records first
})
```

## Conclusion

The transition from MySQL 5.7 to 8.0 can introduce several compatibility issues in the SQL queries used in the provided TypeScript code. The identified queries should be updated according to the suggestions provided to ensure smooth operation and maintain compatibility with the new database version. Always test the queries after making changes to validate their correctness and performance.