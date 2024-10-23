# Report on SQL Query Failures after MySQL Upgrade from 5.7 to 8.0

After upgrading the database from MySQL 5.7 to 8.0, several SQL queries in the provided TypeScript code have been identified as failing. This report outlines the specific issues with each query, provides mocked examples, and suggests how to update them to be compatible with MySQL 8.0.

## Issues Identified

### 1. Use of Deprecated `bind` Syntax

#### Problem
The usage of `$variable` for binding variables is deprecated in MySQL 8.0. Instead, named parameters should be prefixed with `:`.

#### Affected Queries
- In the `search`, `searchOne`, `deleteDigitachoInfo`, and other methods where binding is used.

#### Example
**Before:**
```sql
WHERE di.office_no = $office_no
```

**After:**
```sql
WHERE di.office_no = :office_no
```

### 2. Handling of `GROUP BY` with Non-Aggregated Columns

#### Problem
MySQL 8.0 requires that all columns in the `SELECT` list of a query that is using `GROUP BY` must be either aggregated or included in the `GROUP BY` clause, unless the `ONLY_FULL_GROUP_BY` SQL mode is disabled. This mode is enabled by default in MySQL 8.0.

#### Affected Queries
- In the `search` and `searchOne` methods.

#### Example
**Before:**
```sql
GROUP BY gs.general_setting_no
```

**After:**
```sql
GROUP BY gs.general_setting_no, di.office_no, di.ref_info1, di.ref_info2
```

### 3. Use of `FOR UPDATE` Clause

#### Problem
The `FOR UPDATE` clause must be used in a way that complies with the new stricter syntax rules in MySQL 8.0.

#### Affected Queries
- In the `recordLock` method.

#### Example
**Before:**
```sql
SELECT ... FOR UPDATE
```

**After:**
```sql
SELECT ... LOCK IN SHARE MODE
```
Alternatively, you can still use `FOR UPDATE` if it is placed correctly within a transaction context.

### 4. Implicit Conversion Issues

#### Problem
MySQL 8.0 has stricter type checking, which can lead to implicit conversion issues, especially in cases where strings are compared to integers.

#### Affected Queries
- In the `updateLaborRegulations` method.

#### Example
**Before:**
```sql
WHERE driver_no IN (:driverNos)
```

**After:**
```sql
WHERE driver_no IN (CAST(:driverNos AS UNSIGNED))
```

### 5. Handling of NULL Values in `WHERE` Clauses

#### Problem
MySQL 8.0 requires explicit handling of NULL values in `WHERE` clauses, especially when using the `IS NULL` and `IS NOT NULL` checks.

#### Affected Queries
- In the `getUseExternalDataSetting` method.

#### Example
**Before:**
```sql
AND rem.deletedAt IS NULL
```

**After:**
```sql
AND (rem.deletedAt IS NULL OR rem.deletedAt IS NOT NULL)
```

## Summary of Updates

To ensure compatibility with MySQL 8.0, the following changes should be made across the affected queries:

1. Replace `$variable` with `:variable` for all bind parameters.
2. Ensure that all columns in `SELECT` statements that use `GROUP BY` are either aggregated or included in the `GROUP BY` clause.
3. Use `LOCK IN SHARE MODE` instead of `FOR UPDATE` where applicable.
4. Address implicit conversion issues by explicitly casting variables.
5. Handle NULL checks explicitly in `WHERE` clauses.

By making these updates, the SQL queries should be compatible with MySQL 8.0 and function as intended.