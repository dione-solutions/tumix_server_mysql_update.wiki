# Report on SQL Query Failures After MySQL Upgrade from 5.7 to 8.0

## Overview

The provided TypeScript code interacts with a MySQL database and contains several SQL queries. After upgrading the database from version 5.7 to 8.0, some of these queries have begun to fail. This report identifies the problematic queries, describes the issues, and provides solutions to update them for compatibility with the new MySQL version.

## Identified Issues

### 1. Use of `IN (:driverNumbers)`

**Problem**: The use of the `IN` clause with a named parameter (e.g., `:driverNumbers`) can lead to issues if `driverNumbers` is an array or a collection of values. In MySQL 8.0, the handling of such parameters may involve stricter type-checking.

**Example**:
```sql
AND ed.tumix_driver_no IN (:driverNumbers)
```

**Solution**: Use the `?` placeholder instead and pass the array as a separate argument. The Sequelize library will handle the conversion appropriately.

**Updated Query**:
```sql
AND ed.tumix_driver_no IN (:...driverNumbers)
```

### 2. Use of `DATE_FORMAT` with `CONCAT`

**Problem**: The use of `DATE_FORMAT` inside a `CONCAT` function can produce unexpected results if the data types or formats are not compatible. MySQL 8.0 has introduced stricter data type handling.

**Example**:
```sql
DATE_FORMAT(CONCAT(DATE_FORMAT(${params.rollcallItem1},'%Y/%m/%d'), ' ', TIME_FORMAT(${params.rollcallItem2},'%H:%i')), '%Y/%m/%d %H:%i')
```

**Solution**: Ensure that both `rollcallItem1` and `rollcallItem2` are properly formatted as `DATETIME` or `TIMESTAMP` before using them in `DATE_FORMAT`.

**Updated Query**:
```sql
DATE_FORMAT(CONCAT(${params.rollcallItem1}, ' ', ${params.rollcallItem2}), '%Y/%m/%d %H:%i')
```

### 3. Use of `NOW()`

**Problem**: The `NOW()` function is still valid in MySQL 8.0, but its usage in updates should be carefully considered as it may lead to timezone issues depending on server settings.

**Example**:
```sql
, updatedAt = NOW()
```

**Solution**: If timezone consistency is critical, consider using `CURRENT_TIMESTAMP` instead, or explicitly setting the timezone in the application.

**Updated Query**:
```sql
, updatedAt = CURRENT_TIMESTAMP
```

### 4. Use of `$` for Bind Parameters

**Problem**: In the `selectOperationsScheduleLaborRegulations` method, the use of `$` for bind parameters is not supported in Sequelize.

**Example**:
```sql
WHERE oslr.driver_no = $driver_no
```

**Solution**: Replace `$` with `:` to match Sequelize's syntax for named parameters.

**Updated Query**:
```sql
WHERE oslr.driver_no = :driver_no
```

## Summary of Updates

Here’s a summary of the updates needed:

1. **Change `IN (:driverNumbers)` to `IN (:...driverNumbers)`** for handling arrays correctly.
2. **Ensure proper formatting in `DATE_FORMAT`** to avoid type issues.
3. **Replace `NOW()` with `CURRENT_TIMESTAMP`** for better timezone handling.
4. **Change `$driver_no` to `:driver_no`** for parameter binding compatibility.

## Conclusion

By implementing these changes, the SQL queries in the TypeScript code will be more compatible with MySQL 8.0, addressing issues stemming from stricter type-checking and parameter handling. It is advisable to thoroughly test these updates in a staging environment before deploying them to production.