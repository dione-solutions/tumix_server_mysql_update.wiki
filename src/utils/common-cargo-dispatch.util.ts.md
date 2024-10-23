# SQL Query Update Report for MySQL 8.0 Compatibility

## Overview

The provided TypeScript code interacts with a SQL database using Sequelize, and it appears to be failing after an upgrade from MySQL version 5.7 to 8.0. The changes in MySQL 8.0 may affect the syntax and behavior of certain SQL queries, particularly regarding reserved keywords, default values, and other SQL standards.

## Identified Issues and Solutions

### 1. Use of Backticks for Identifiers

**Problem**: MySQL 8.0 is stricter about identifier quoting. The code uses double quotes for string literals and backticks for identifiers. However, it is important to use single quotes for string literals and backticks for identifiers.

**Example**: 
```sql
w.work_start_time >= " + tdata + " 00:00:00"
```

**Update**:
```sql
w.work_start_time >= '" + tdata + " 00:00:00"
```

### 2. Handling of NULL Values

**Problem**: The behavior of NULL handling in MySQL has been updated in 8.0. Queries that rely on conditions like `deletedAt > now() OR deletedAt IS NULL` should be reviewed to ensure they behave as expected.

**Example**:
```sql
AND ( tn.deletedAt > now() OR tn.deletedAt IS NULL )
```

**Update**: 
Revising the logic to use `IS NULL` checks should be done cautiously, ensuring that the logic reflects the intended behavior.

### 3. Reserved Keywords

**Problem**: Some identifiers used in the queries may now be reserved keywords in MySQL 8.0. For instance, using `order` as an identifier needs to be avoided or quoted.

**Example**:
```sql
ORDER BY timeline_start ASC
```

**Update**:
If `timeline_start` is a reserved keyword, ensure to use backticks:
```sql
ORDER BY `timeline_start` ASC
```

### 4. Subquery Handling

**Problem**: The subqueries used in the `SELECT` statements may behave differently in MySQL 8.0, especially when using `COUNT(*)` or other aggregate functions.

**Example**:
```sql
SELECT COUNT(*) FROM truck_negotiation AS tn WHERE tn.show_cargo_no = ca.cargo_no
```

**Update**: Ensure that subqueries are properly indexed and optimized for performance. If necessary, convert them into JOINs to improve performance.

### 5. Use of `now()`

**Problem**: The function `now()` is still supported, but its usage should be validated in the context of time zones and how MySQL 8.0 handles timestamps.

**Example**:
```sql
AND ( tn.deletedAt > now() OR tn.deletedAt IS NULL )
```

**Update**:
Consider using `CURRENT_TIMESTAMP` instead:
```sql
AND ( tn.deletedAt > CURRENT_TIMESTAMP OR tn.deletedAt IS NULL )
```

### 6. Default Values and Strict SQL Mode

**Problem**: MySQL 8.0 has introduced strict SQL mode by default. Queries that rely on implicit conversions or default values may fail.

**Solution**: Review all queries for implicit conversions and explicitly define data types as needed.

## Mocked Example of an Update

### Original Query
```sql
SELECT
    w.*
FROM working_time AS w
WHERE
    w.driver_no = $driver_no
AND ( w.work_start_time >= " + tdata + " 00:00:00" AND w.work_start_time <= " + tdata + " 23:59:59" )
```

### Updated Query
```sql
SELECT
    w.*
FROM working_time AS w
WHERE
    w.driver_no = $driver_no
AND ( w.work_start_time >= '" + tdata + " 00:00:00' AND w.work_start_time <= '" + tdata + " 23:59:59' )
```

## Conclusion

Each SQL query should be carefully reviewed and tested against MySQL 8.0 to ensure compatibility. The changes in identifier quoting, reserved keywords, NULL handling, subquery behavior, and default values may require significant modifications to the existing queries. Testing and validation are crucial to ensure the application functions correctly after the database upgrade.