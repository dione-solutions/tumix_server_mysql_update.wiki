# SQL Compatibility Report for Migration from MySQL 5.7 to 8.0

## Overview
The migration from MySQL 5.7 to MySQL 8.0 can introduce breaking changes in SQL queries due to new default behaviors, deprecated features, and stricter SQL modes. This report identifies problematic queries in the provided TypeScript code and suggests modifications to ensure compatibility with MySQL 8.0.

## Identified Issues and Suggested Fixes

### 1. Use of `$` for Bind Parameters
**Problem**: The use of `$parameterName` for bind parameters is deprecated in MySQL 8.0. Instead, named parameters should be prefixed with `:`.

**Example**:
```sql
WHERE office_no = $officeNo
```
**Updated Query**:
```sql
WHERE office_no = :officeNo
```

### 2. `GROUP_CONCAT` with `ORDER BY` Clause
**Problem**: The behavior of `GROUP_CONCAT` may change if the `ORDER BY` clause is not properly specified, especially when using `SEPARATOR`. Ensure that the syntax adheres to the new standards.

**Example**:
```sql
GROUP_CONCAT( clp.cargo_load_place_no ORDER BY clp.cargo_load_place_no ASC SEPARATOR ',' )
```
**Updated Query**:
```sql
GROUP_CONCAT( clp.cargo_load_place_no ORDER BY clp.cargo_load_place_no SEPARATOR ',' )
```
*Note*: The `ASC` keyword can be omitted since the default order is ascending.

### 3. Handling of `NULL` in `WHERE` Clauses
**Problem**: MySQL 8.0 has stricter handling of `NULL` values in `WHERE` clauses. Ensure that `NULL` checks are explicit.

**Example**:
```sql
AND (df.deletedAt > now() OR df.deletedAt IS NULL)
```
**Updated Query**:
```sql
AND df.deletedAt IS NULL OR df.deletedAt > NOW()
```

### 4. Removal of `GROUP BY` Implicit Behavior
**Problem**: MySQL 8.0 enforces stricter SQL modes that may cause implicit grouping behavior to fail. All selected fields must either be aggregated or included in the `GROUP BY` clause.

**Example**:
```sql
GROUP BY clp.cargo_no
```
**Updated Query**:
Ensure all selected fields are either aggregated or included in the `GROUP BY` clause.

### 5. `EXTRACT` Function Usage
**Problem**: The `EXTRACT` function may behave differently in terms of default value handling. Ensure that the function is used correctly.

**Example**:
```sql
EXTRACT(YEAR FROM clp_ls.max_load_date)
```
**Updated Query**:
Make sure that `max_load_date` is never `NULL`, or handle potential `NULL` values explicitly.

### 6. Use of `IFNULL`
**Problem**: The `IFNULL` function may be replaced with `COALESCE`, which is ANSI SQL compliant.

**Example**:
```sql
IFNULL(clp.address_1, "")
```
**Updated Query**:
```sql
COALESCE(clp.address_1, "")
```

### 7. `JOIN` Syntax
**Problem**: Implicit joins are discouraged in MySQL 8.0. Ensure that all joins are explicitly defined.

**Example**:
```sql
LEFT JOIN truck_number_setting tns1
```
**Updated Query**:
Ensure there is an explicit `ON` clause for every join.

### 8. `SEPARATOR` in `GROUP_CONCAT`
**Problem**: The `SEPARATOR` keyword must be used correctly within the `GROUP_CONCAT` function.

**Example**:
```sql
GROUP_CONCAT(clp.cargo_load_place_no ORDER BY clp.cargo_load_place_no ASC SEPARATOR ',')
```
**Updated Query**:
Ensure that the `SEPARATOR` is placed correctly and conforms to the new syntax.

## Mocked Example
### Original Query
```sql
SELECT
    office_no,
    corporate_capacity,
    corporate_capacity_position,
    ...
FROM
    office
WHERE
    office_no = $officeNo
    AND deletedAt IS NULL
```

### Updated Query
```sql
SELECT
    office_no,
    corporate_capacity,
    corporate_capacity_position,
    ...
FROM
    office
WHERE
    office_no = :officeNo
    AND deletedAt IS NULL
```

## Conclusion
The provided TypeScript code contains several SQL queries that require modifications for compatibility with MySQL 8.0. The issues primarily relate to parameter binding, aggregation behavior, and handling of `NULL` values. Careful attention to these areas will ensure that the application continues to function correctly after the database upgrade.