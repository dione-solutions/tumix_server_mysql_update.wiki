# SQL Query Migration Report for TypeScript Code

## Overview
The provided TypeScript code interacts with a SQL database using Sequelize ORM. After upgrading from MySQL version 5.7 to 8.0, certain SQL queries may fail due to changes in SQL syntax, reserved keywords, or other behavioral changes in MySQL. This report identifies the failing queries and suggests modifications to make them compatible with MySQL 8.0.

## Identified Issues and Solutions

### 1. Use of `$` for Bind Variables
**Problem:**
The queries in the code use `$variable_name` for bind variables, which is not supported by MySQL 8.0. Instead, the `:` prefix should be used for named parameters.

**Example:**
```sql
WHERE office_service_option.office_service_option_no IN (
    SELECT MAX(office_service_option_no)
    FROM office_service_option
    WHERE office_no = $office_no
    GROUP BY service_option_no
)
```

**Updated Version:**
```sql
WHERE office_service_option.office_service_option_no IN (
    SELECT MAX(office_service_option_no)
    FROM office_service_option
    WHERE office_no = :office_no
    GROUP BY service_option_no
)
```

### 2. `NOW()` Function in `UPDATE` Statements
**Problem:**
In MySQL 8.0, the handling of timestamps in `UPDATE` statements has become stricter, and it is advisable to use `CURRENT_TIMESTAMP` instead of `NOW()` for better compatibility.

**Example:**
```sql
UPDATE user_authority
SET updated_user_no = :user_no,
    deletedAt = NOW()
WHERE ...
```

**Updated Version:**
```sql
UPDATE user_authority
SET updated_user_no = :user_no,
    deletedAt = CURRENT_TIMESTAMP
WHERE ...
```

### 3. Handling of `deletedAt` in Soft Deletes
**Problem:**
MySQL 8.0 has improved handling of NULL values and defaults. Ensure that when using `deletedAt`, the field is set explicitly to `NULL` if necessary.

**Example:**
```sql
AND deletedAt IS NULL
```

**Updated Version:**
No change is needed for this line, but ensure that `deletedAt` is handled properly in the application logic.

### 4. Missing `AS` for Aliases
**Problem:**
MySQL 8.0 requires the use of the `AS` keyword for column aliases, especially when using expressions.

**Example:**
```sql
service_option_master.option_name as "service_option_master.option_name"
```

**Updated Version:**
```sql
service_option_master.option_name AS "service_option_master.option_name"
```

### 5. Use of Deprecated SQL Modes
**Problem:**
Some SQL modes might have been deprecated or changed in MySQL 8.0. Check the application's SQL modes and adjust queries accordingly.

**Example:**
If strict mode is enabled:
```sql
SELECT * FROM some_table WHERE id = NULL  -- This will fail
```

**Updated Version:**
```sql
SELECT * FROM some_table WHERE id IS NULL  -- Correct usage
```

## Summary of Changes Required
- Replace `$variable_name` with `:variable_name` in all queries.
- Update `NOW()` to `CURRENT_TIMESTAMP` in `UPDATE` and `INSERT` statements.
- Ensure that aliases are defined using the `AS` keyword.
- Review the use of `deletedAt` to ensure compatibility with new NULL handling.
- Check and update any deprecated SQL modes or behaviors.

## Conclusion
The migration from MySQL 5.7 to 8.0 necessitates careful review and updates to SQL queries to ensure compatibility. The above changes should help in resolving the issues encountered in the provided TypeScript code. It is advisable to test each query after making the updates to ensure that they function as expected in the new database environment.