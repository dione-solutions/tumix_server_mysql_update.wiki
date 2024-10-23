# Report on SQL Query Failures After MySQL Upgrade from 5.7 to 8.0

## Overview

The provided TypeScript code interacts with a MySQL database and contains several SQL queries. After upgrading the database from version 5.7 to 8.0, some of these queries have begun to fail. This report identifies the problematic queries, describes the issues, and provides solutions to update them for compatibility with the new MySQL version.

## Identified Issues and Solutions

### 1. Use of `IN (:driverNumbers)` with Bind Variables

**Problem**: In MySQL 8.0, the handling of bind variables in `IN` clauses has become stricter. When using arrays, the syntax may lead to unexpected results or errors.

**Affected Queries**:
- `getCallList`
- `getCallListForBefore`
- `getCallListForAfter`

**Current SQL Example**:
```sql
AND ed.tumix_driver_no IN (:driverNumbers)
```

**Solution**: Convert the array of driver numbers into a comma-separated string or use the `bind` option with `sequelize` to handle the array correctly.

**Updated SQL Example**:
```ts
const sql = `
  ...
  AND ed.tumix_driver_no IN (:...driverNumbers)
  ...
`;
```

### 2. Use of `NOW()` in Update Statements

**Problem**: The use of `NOW()` in the `UPDATE` statement may not be compatible with the new version if the SQL mode has changed. 

**Affected Query**:
- `clearRollcallDriveRecBaseForDailyReport`

**Current SQL Example**:
```sql
,updatedAt = NOW()
```

**Solution**: Replace `NOW()` with `CURRENT_TIMESTAMP` or use a parameter for the current time.

**Updated SQL Example**:
```ts
, updatedAt = CURRENT_TIMESTAMP
```

### 3. Use of `$` for Bind Variables

**Problem**: The use of `$` for bind variables in the SQL query is not supported in MySQL 8.0. It expects `:` instead.

**Affected Query**:
- `selectOperationsScheduleLaborRegulations`

**Current SQL Example**:
```sql
WHERE oslr.driver_no = $driver_no
```

**Solution**: Change the syntax to use `:` for bind variables.

**Updated SQL Example**:
```ts
WHERE oslr.driver_no = :driver_no
```

### 4. Potential Issues with `DATE_FORMAT` and Date Handling

**Problem**: The handling of date formats may produce unexpected results due to changes in the SQL mode that affect strictness of date formats in MySQL 8.0.

**Affected Queries**:
- All queries utilizing `DATE_FORMAT`

**Current SQL Example**:
```sql
DATE_FORMAT(${params.rollcallItem1},'%Y/%m/%d %H:%i') AS rollcall_datetime
```

**Solution**: Ensure that the date formats match the expected formats in MySQL 8.0. If necessary, consider using `CAST` or `CONVERT` functions to ensure compatibility.

**Updated SQL Example**:
```sql
CAST(${params.rollcallItem1} AS DATETIME) AS rollcall_datetime
```

## Conclusion

After upgrading to MySQL 8.0, the provided TypeScript code requires several updates to ensure compatibility with the new SQL standards and practices. The identified issues primarily revolve around stricter handling of bind variables, date formats, and SQL function usage. The suggested updates should resolve the failures and allow the application to function correctly with the new database version. 

Make sure to thoroughly test each query after implementing the changes to confirm that they work as expected in the upgraded database environment.