# SQL Query Compatibility Report: Migration from MySQL 5.7 to MySQL 8.0

## Overview

The migration from MySQL 5.7 to MySQL 8.0 has introduced several changes that may affect the existing SQL queries in the codebase. Below, we identify the queries that are likely to fail due to these changes, describe the problems, and provide suggested updates for each.

## Identified Issues and Suggested Fixes

### 1. Use of `NOW()`

#### Problem
In MySQL 8.0, the use of `NOW()` in conditions can behave differently due to the new default SQL mode settings. Queries that check against `NOW()` may fail if the server's time zone is not correctly set.

#### Affected Queries
- Multiple queries in the `selectOperationOrderData`, `selectCargoLoadPlaceInfo`, and `getWorkingTimes` methods.

#### Suggested Fix
Replace `NOW()` with `CURRENT_TIMESTAMP` for more consistent behavior. Additionally, ensure that the server's time zone is configured correctly.

**Example Update:**
```sql
AND (wt.deletedAt > CURRENT_TIMESTAMP OR wt.deletedAt IS NULL)
```

### 2. `GROUP_CONCAT` and `IFNULL`

#### Problem
The behavior of `GROUP_CONCAT` and similar aggregate functions can be affected by changes in the SQL mode. The use of `IFNULL()` should be replaced with `COALESCE()` for better compatibility across versions.

#### Affected Queries
- `selectCargoSecWorkInfo`
- `selectCargoMaterialInfo`

#### Suggested Fix
Replace `IFNULL()` with `COALESCE()`.

**Example Update:**
```sql
SELECT
    GROUP_CONCAT(COALESCE(swm.sec_work_name, '') SEPARATOR '／') AS sec_work
```

### 3. Handling of `NULL` Values

#### Problem
MySQL 8.0 has introduced stricter handling of `NULL` values in certain contexts, especially when it comes to comparisons and joins.

#### Affected Queries
- Various queries that involve `JOIN` conditions with `NULL` checks.

#### Suggested Fix
Ensure that all `NULL` checks are explicitly handled, e.g., using `IS NULL` or `IS NOT NULL` where applicable.

**Example Update:**
```sql
ON (clp.cargo_load_place_no = oo.cargo_load_place_no AND clp.deletedAt IS NULL)
```

### 4. Default SQL Modes

#### Problem
MySQL 8.0 has introduced new default SQL modes that may affect query execution, such as `ONLY_FULL_GROUP_BY`, which requires that all non-aggregated columns in the `SELECT` clause be included in the `GROUP BY` clause.

#### Affected Queries
- `selectOperationOrderData`
- `selectCargoLoadPlaceInfo`

#### Suggested Fix
Ensure that all selected fields that are not aggregated are included in the `GROUP BY` clause.

**Example Update:**
```sql
GROUP BY
    wt.working_time_no, oo.truck_no, d.driver_no, ca.cargo_no, c.chip_date, t.truck_no
```

### 5. String Comparisons

#### Problem
String comparisons may behave differently in MySQL 8.0 due to changes in collation settings. Ensure that string comparisons are case-sensitive or case-insensitive as required.

#### Affected Queries
- Any query involving string comparisons, especially in `WHERE` clauses.

#### Suggested Fix
Explicitly specify the collation if necessary.

**Example Update:**
```sql
WHERE clp.place_name COLLATE utf8mb4_general_ci = "desired_value"
```

## Summary

The migration to MySQL 8.0 introduces various changes that require careful examination of existing SQL queries. By addressing the issues outlined above, we can ensure that the codebase remains compatible with the new database version. It is essential to test each query thoroughly after making updates to confirm that they function as expected.