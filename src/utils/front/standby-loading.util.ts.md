# SQL Query Update Report for MySQL 8.0 Migration

## Introduction
The migration from MySQL version 5.7 to 8.0 may introduce certain changes that can affect existing SQL queries. This report identifies potential issues in the provided TypeScript code and suggests updates to ensure compatibility with MySQL 8.0.

## Identified Issues

### 1. Use of `IF` with NULL in `TRIM(CONCAT(...))`
**Query Segment:**
```sql
TRIM(CONCAT((IF(d.deletedAt is null, '', '(削除)')), d.sei, ' ', d.mei)) AS driver_name
```

**Problem:**
The use of `IF` in this context may be problematic in MySQL 8.0 due to stricter handling of NULL values.

**Suggested Update:**
Replace the `IF` function with `COALESCE`, which provides a default value if the first argument is NULL.

**Updated Example:**
```sql
TRIM(CONCAT(COALESCE(d.deletedAt, ''), d.sei, ' ', d.mei)) AS driver_name
```

### 2. Implicitly Handling NULL with `AND`
**Query Segment:**
```sql
${!where?.driverNo || where.driverNo.length <= 0 ? 'AND d.deletedAt IS NULL' : ''}
```

**Problem:**
In MySQL 8.0, conditions that rely on implicit conversions may fail if `deletedAt` is NULL.

**Suggested Update:**
Ensure that the condition explicitly checks for NULL before applying the AND clause.

**Updated Example:**
```sql
${!where?.driverNo || where.driverNo.length <= 0 ? 'AND d.deletedAt IS NULL' : ''}
```
No change is needed if the logic is already correct, but verify that `deletedAt` is indeed checked for NULL.

### 3. Use of `IN` with empty array
**Query Segment:**
```sql
${where?.placeType?.length > 0 ? 'AND drp.place_type IN ( :placeType )' : ''}
```

**Problem:**
Passing an empty array to `IN` may lead to unexpected results in MySQL 8.0.

**Suggested Update:**
Add a condition to prevent the query from failing when `placeType` is an empty array.

**Updated Example:**
```sql
${where?.placeType?.length > 0 ? 'AND drp.place_type IN ( :placeType )' : 'AND 1=1'}
```

### 4. Use of `AND` with `NULL` values
**Query Segment:**
```sql
${where.inHouseDriverFlag && where.generalEmployeeFlag ? 'AND ( d.in_house_driver_flag = 1 OR d.general_employee_flag = 1 )' : ...}
```

**Problem:**
Logical expressions that include NULLs can yield unexpected results.

**Suggested Update:**
Ensure that the boolean flags are explicitly checked for NULL.

**Updated Example:**
```sql
${where.inHouseDriverFlag != null && where.generalEmployeeFlag != null ? 'AND ( d.in_house_driver_flag = 1 OR d.general_employee_flag = 1 )' : ...}
```

### 5. Handling of JSON data (if applicable)
**General Note:**
If your database schema has changed and now uses JSON data types, ensure that the queries accommodate JSON functions available in MySQL 8.0.

**Suggested Update:**
Utilize functions like `JSON_EXTRACT`, `JSON_UNQUOTE`, or other relevant JSON functions when querying JSON fields.

**Updated Example:**
```sql
SELECT JSON_UNQUOTE(JSON_EXTRACT(data_column, '$.key')) AS value FROM your_table;
```
### 6. Use of `NULL` in CASE Statements
**Query Segment:**
```sql
CASE
    WHEN o.corporation_name IS NOT NULL THEN o.corporation_name
    WHEN s.corporation_name IS NOT NULL THEN s.corporation_name
END AS corporation_name
```

**Problem:**
Handling NULL values in CASE statements may behave differently.

**Suggested Update:**
Make sure to use `COALESCE` to handle potential NULL values.

**Updated Example:**
```sql
COALESCE(o.corporation_name, s.corporation_name) AS corporation_name
```

## Conclusion
The SQL queries in the provided TypeScript code may encounter issues when migrating from MySQL 5.7 to 8.0 due to stricter handling of NULL values, implicit conversions, and other changes. The suggested updates aim to ensure compatibility with the new database version. It is recommended to test each query after making the proposed changes to confirm their functionality in MySQL 8.0.