# Report: SQL Query Failures After MySQL Upgrade from 5.7 to 8.0

This report outlines the issues encountered with SQL queries in the TypeScript code after upgrading the MySQL database from version 5.7 to 8.0. The report identifies potential queries that may be failing and suggests updates to ensure compatibility with the new database version.

## Problem Overview

MySQL 8.0 introduced several changes that may break compatibility with existing queries from version 5.7. Common issues include:

1. **Changes in Default SQL Modes**: MySQL 8.0 has stricter default SQL modes, which can affect how queries are executed.
2. **Deprecation of Certain Features**: Some SQL features and functions may have been deprecated or altered.
3. **Character Set and Collation Changes**: The default character set has changed, which can impact string comparisons and queries.
4. **Changes in the Handling of NULLs**: The way NULL values are treated in certain contexts has been modified.

## Identified Issues and Proposed Fixes

### 1. SQL Modes and Strictness

#### Problem:
In MySQL 8.0, the default SQL mode includes `STRICT_TRANS_TABLES`, which may cause queries that would previously succeed to fail if they encounter invalid data. 

#### Example:
```sql
INSERT INTO suppliers (supplier_no, name) VALUES (NULL, 'Supplier A')
```
This would fail if `supplier_no` is defined as `NOT NULL`.

#### Fix:
Ensure that all data being inserted or updated adheres to the constraints defined in the database schema. Use explicit checks or modify the SQL mode if necessary.

### 2. Deprecation of `GROUP BY` Behavior

#### Problem:
MySQL 8.0 requires all columns in the `SELECT` clause to be included in the `GROUP BY` clause unless they are aggregated. This can cause existing queries to fail.

#### Example:
```sql
SELECT id, name FROM suppliers GROUP BY id
```
This will fail if `name` is not aggregated.

#### Fix:
Update queries to include all selected fields in the `GROUP BY` clause or aggregate them:
```sql
SELECT id, name FROM suppliers GROUP BY id, name
```

### 3. Changes in Character Set and Collation

#### Problem:
The default character set for new databases is now `utf8mb4`, which can lead to issues with string comparisons if existing data is in a different character set.

#### Example:
```sql
SELECT * FROM suppliers WHERE name = 'Supplier A'
```
This may yield different results if the character set is mismatched.

#### Fix:
Ensure that all string comparisons account for the character set:
```sql
SELECT * FROM suppliers WHERE CONVERT(name USING utf8mb4) = 'Supplier A'
```

### 4. NULL Handling Changes

#### Problem:
MySQL 8.0 has made changes in how NULL values are treated in certain contexts, which can lead to unexpected results or errors.

#### Example:
```sql
SELECT * FROM suppliers WHERE supplier_no IS NULL
```
This may not return results as expected if NULL handling has changed.

#### Fix:
Review all queries involving NULL checks and ensure they are valid in the new context.

## Conclusion

After upgrading from MySQL 5.7 to 8.0, several SQL queries in the provided TypeScript code may fail due to stricter SQL modes, deprecations, character set changes, and NULL handling. Each identified problem requires careful review and potential modification of the SQL queries to ensure compatibility with the new version. 

Testing all queries in a staging environment is recommended before deploying to production to identify any further issues that may arise from the upgrade.