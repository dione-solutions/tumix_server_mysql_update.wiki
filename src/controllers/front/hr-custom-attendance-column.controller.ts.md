# Report on SQL Query Failures Post MySQL Upgrade from 5.7 to 8.0

## Overview
After upgrading the SQL database from version 5.7 to version 8.0, several queries in the TypeScript codebase are failing. The upgrade introduces stricter SQL syntax rules, changes in default settings, and new reserved keywords, which may affect the existing queries. This report identifies the failing queries, provides mock examples, and suggests updates to make them compatible with MySQL 8.0.

## Identified Issues and Suggested Fixes

### 1. Use of Reserved Keywords
**Problem:**
In MySQL 8.0, certain previously non-reserved keywords may now be reserved. For example, using `pattern` or `output` as column names can lead to syntax errors.

**Example:**
```sql
SELECT * FROM office_attendance_output WHERE pattern_no = ?;
```

**Update:**
To avoid conflicts with reserved keywords, enclose them in backticks.
```sql
SELECT * FROM office_attendance_output WHERE `pattern_no` = ?;
```

### 2. JSON Data Handling
**Problem:**
MySQL 8.0 has improved JSON handling capabilities, which may result in queries failing if they rely on older functions or syntax.

**Example:**
Using `JSON_EXTRACT` incorrectly may lead to errors:
```sql
SELECT JSON_EXTRACT(data, '$.key') FROM table_name;
```

**Update:**
Ensure the JSON path syntax is correct and use `->>` to extract values as text.
```sql
SELECT data->>'$.key' FROM table_name;
```

### 3. Default Authentication Plugin
**Problem:**
MySQL 8.0 defaults to the `caching_sha2_password` authentication plugin, which may not be supported by the application if it's not configured properly.

**Example:**
Connection failures due to authentication issues when using older clients.

**Update:**
Ensure the application is configured to use the new authentication plugin or modify user accounts to use the previous plugin.
```sql
ALTER USER 'username'@'host' IDENTIFIED WITH mysql_native_password BY 'password';
```

### 4. Changes in SQL Modes
**Problem:**
MySQL 8.0 has stricter SQL modes that can cause queries to fail due to non-compliance with new standards, such as `ONLY_FULL_GROUP_BY`.

**Example:**
A query using `GROUP BY` without all selected columns:
```sql
SELECT office_no, COUNT(*) FROM office_attendance_output GROUP BY office_no;
```

**Update:**
Ensure that all non-aggregated columns in the `SELECT` clause are included in the `GROUP BY` clause:
```sql
SELECT office_no, COUNT(*) FROM office_attendance_output GROUP BY office_no, another_column;
```

### 5. Deprecation of Certain Functions
**Problem:**
Some functions that were available in MySQL 5.7 have been deprecated or removed in MySQL 8.0.

**Example:**
Using `GET_LOCK()` may behave differently or return unexpected results.

**Update:**
Review the usage of deprecated functions and replace them with recommended alternatives. For locking mechanisms, consider using transactions or other concurrency controls.

### 6. Changes in Indexing and Performance
**Problem:**
Performance issues due to changes in how indexes are managed and utilized.

**Example:**
Queries that relied heavily on certain index types may now perform poorly.

**Update:**
Analyze slow queries using `EXPLAIN` and optimize indexing strategies. Consider using new indexing features introduced in MySQL 8.0, such as invisible indexes, to improve performance.

## Conclusion
The transition from MySQL 5.7 to 8.0 introduces several challenges, primarily due to stricter syntax rules, reserved keywords, and changes in functions and authentication methods. The above points outline the key areas that require attention in the TypeScript codebase. It is recommended to thoroughly test all SQL queries after making the suggested updates to ensure compatibility and performance in the new environment.