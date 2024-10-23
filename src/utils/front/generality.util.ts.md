# Report on SQL Query Failures Due to MySQL Upgrade from 5.7 to 8.0

## Overview
The transition from MySQL 5.7 to 8.0 has introduced several changes that may affect existing SQL queries. This report identifies specific segments of the TypeScript code that are failing due to these changes and provides recommendations for resolving the issues.

## Identified Issues

### 1. Use of `STR_TO_DATE` with Bind Variables
**Problem:**
The queries are using `STR_TO_DATE` with bind variables in a manner that may not be compatible with MySQL 8.0. The `$` character is typically not recognized as a placeholder for bind variables in MySQL.

**Example:**
```sql
AND ( date (o.start_date) >= STR_TO_DATE($tf_datetime, '%Y-%m-%d') )
```

**Solution:**
Replace `$tf_datetime` with `:tf_datetime` to adhere to the expected syntax for named bind parameters.

**Updated Query:**
```sql
AND ( date (o.start_date) >= STR_TO_DATE(:tf_datetime, '%Y-%m-%d') )
```

### 2. Use of `IFNULL` with Aliases
**Problem:**
Use of `IFNULL` with aliases in subqueries may lead to issues due to stricter SQL mode settings in MySQL 8.0.

**Example:**
```sql
IFNULL(( SELECT ua.role FROM user_authority ua LEFT JOIN general_setting gs ON ua.role = gs.setting_value WHERE ua.user_no = u.user_no AND ua.deletedAt IS NULL AND gs.setting_type = 'AUTHORITY' AND gs.setting_key = 'ADMINISTRATOR' LIMIT 1 ), 0) AS 'administrator'
```

**Solution:**
Use `COALESCE` instead of `IFNULL` as `COALESCE` is more universally accepted and preferred in SQL standards.

**Updated Query:**
```sql
COALESCE(( SELECT ua.role ... ), 0) AS administrator
```

### 3. Handling of `NULL` values
**Problem:**
MySQL 8.0 has introduced stricter handling of `NULL` values which may lead to unexpected behavior if not handled properly.

**Example:**
```sql
WHERE o.office_no is not null
```

**Solution:**
Ensure that all comparisons with `NULL` are explicitly handled using `IS NOT NULL` or `IS NULL`.

**Updated Query:**
```sql
WHERE o.office_no IS NOT NULL
```

### 4. SQL Mode Changes
**Problem:**
The default SQL mode has changed in MySQL 8.0, which may cause issues with queries that rely on old behaviors. 

**Example:**
Queries that rely on implicit conversions or allow invalid dates may now fail.

**Solution:**
Check the SQL modes that are set in the MySQL configuration and adjust your queries to comply with the new SQL modes. 

**Mocked Example:**
If a query was relying on implicit conversion of a string to a date, you should ensure that the date is explicitly formatted.

**Updated Query:**
```sql
AND ( o.start_date >= :tf_datetime )  -- Ensure :tf_datetime is a valid date
```

### 5. Use of Backticks for Identifiers
**Problem:**
While backticks are still supported, it’s encouraged to use standard SQL double quotes for identifiers to avoid ambiguity with string literals.

**Example:**
```sql
SELECT `office_no`, `corporation_name` FROM `office`
```

**Solution:**
Replace backticks with double quotes.

**Updated Query:**
```sql
SELECT "office_no", "corporation_name" FROM "office"
```

## Conclusion
The upgrade from MySQL 5.7 to 8.0 requires several adjustments to existing SQL queries in the TypeScript code. By addressing the identified issues, including the use of bind variables, handling of `NULL` values, and compliance with new SQL modes, the queries can be updated to function correctly with the new database version. 

It is advisable to run thorough tests after making these changes to ensure that the application behaves as expected.