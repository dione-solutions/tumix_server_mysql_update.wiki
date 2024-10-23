# SQL Migration Report: Issues Identified in TypeScript Code

## Overview
This report outlines the SQL queries in the TypeScript code that may be failing after the upgrade from MySQL version 5.7 to 8.0. Each identified issue is presented with a description of the problem, a mocked example, and a suggested update to ensure compatibility with the new database version.

## Identified Issues

### Issue 1: Use of `CURRENT_TIME()`
**Problem:**
MySQL 8.0 has stricter handling of date and time functions, especially regarding comparisons with `NULL`. Using `CURRENT_TIME()` in combination with comparisons can lead to unexpected behaviors, particularly when dealing with soft-deleted records.

**Mocked Example:**
```sql
WHERE (CargoNegotiation.deletedAt > CURRENT_TIME() OR CargoNegotiation.deletedAt IS NULL)
```

**Suggested Update:**
Replace `CURRENT_TIME()` with `NOW()` to ensure the comparison is made against the current timestamp, which is more appropriate for this context.

**Updated Query:**
```sql
WHERE (CargoNegotiation.deletedAt > NOW() OR CargoNegotiation.deletedAt IS NULL)
```

### Issue 2: Comparison with `NULL`
**Problem:**
In MySQL 8.0, comparisons involving `NULL` might not behave as expected in some complex queries. Specifically, the handling of `NULL` in conjunction with other conditions can yield different results.

**Mocked Example:**
```sql
AND (cargoQsha.deletedAt > CURRENT_TIME() OR cargoQsha.deletedAt IS NULL)
```

**Suggested Update:**
Using `IS NULL` conditions in conjunction with comparison operators within the same logical condition can be risky. Ensure that the logic is clear and that you're handling `NULL` correctly.

**Updated Query:**
```sql
AND (cargoQsha.deletedAt IS NULL OR cargoQsha.deletedAt > NOW())
```

### Issue 3: Ambiguous Aliases
**Problem:**
MySQL 8.0 requires stricter adherence to aliasing, especially in complex queries with multiple joins. Using ambiguous aliases can lead to confusion and potential errors.

**Mocked Example:**
```sql
SELECT cargoQsha_cargo.listen_flag AS "cargoQsha.cargo.listen_flag"
```

**Suggested Update:**
Ensure that aliases are clearly defined and that there is no ambiguity in the selected fields.

**Updated Query:**
```sql
SELECT cargoQsha_cargo.listen_flag AS "listen_flag"
```

### Issue 4: Handling of Soft Deletes
**Problem:**
The logic for handling soft deletes (using `deletedAt`) may need to be adjusted to ensure compatibility with MySQL 8.0. The current logic can lead to incorrect results if not properly structured.

**Mocked Example:**
```sql
LEFT OUTER JOIN cargo_qsha AS cargoQsha
ON CargoNegotiation.cargo_qsha_no = cargoQsha.cargo_qsha_no 
AND (cargoQsha.deletedAt > CURRENT_TIME() OR cargoQsha.deletedAt IS NULL)
```

**Suggested Update:**
Refactor the join conditions to ensure that soft deletes are handled correctly and consistently across all joins.

**Updated Query:**
```sql
LEFT OUTER JOIN cargo_qsha AS cargoQsha
ON CargoNegotiation.cargo_qsha_no = cargoQsha.cargo_qsha_no 
AND (cargoQsha.deletedAt IS NULL OR cargoQsha.deletedAt > NOW())
```

## Summary of Changes
The following changes should be applied to the SQL queries in the TypeScript code to ensure compatibility with MySQL 8.0:

1. Replace `CURRENT_TIME()` with `NOW()` for accurate timestamp comparisons.
2. Use clear and unambiguous conditions when checking for `NULL`.
3. Ensure all aliases are clearly defined and avoid ambiguity.
4. Refactor join conditions to consistently handle soft deletes.

By implementing these changes, the SQL queries should function correctly under MySQL 8.0, maintaining the integrity and accuracy of the data retrieval processes.