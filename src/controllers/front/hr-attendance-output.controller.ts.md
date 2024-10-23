# Report on SQL Query Failures After MySQL Upgrade

## Overview
The TypeScript code provided is responsible for processing attendance data and interacting with a MySQL database using Sequelize. After upgrading from MySQL version 5.7 to 8.0, certain SQL queries may fail due to changes in SQL syntax, reserved keywords, and default configurations. This report outlines the identified issues in the SQL queries, provides examples of failing queries, and suggests updates to ensure compatibility with MySQL 8.0.

## Identified Issues and Solutions

### 1. Reserved Keywords
**Problem:** MySQL 8.0 has stricter rules regarding reserved keywords. For instance, the keyword `ORDER` is reserved.

**Example of Failing Query:**
```sql
SELECT * FROM attendance ORDER BY driver_no;
```

**Solution:** If any column names are reserved keywords, they should be wrapped in backticks. 

**Updated Query:**
```sql
SELECT * FROM attendance ORDER BY `driver_no`;
```

### 2. JSON Data Type Support
**Problem:** MySQL 8.0 has enhanced support for JSON data types. If the queries are using JSON functions from MySQL 5.7, they may fail due to changes in syntax or behavior.

**Example of Failing Query:**
```sql
SELECT JSON_EXTRACT(data, '$.driver_no') FROM attendance;
```

**Solution:** Ensure that the JSON function is correctly used according to the updated syntax in MySQL 8.0.

**Updated Query:**
```sql
SELECT JSON_UNQUOTE(JSON_EXTRACT(data, '$.driver_no')) FROM attendance;
```

### 3. Default Authentication Plugin
**Problem:** MySQL 8.0 uses `caching_sha2_password` as the default authentication plugin instead of `mysql_native_password`. This may cause connection issues if the client library does not support the new plugin.

**Solution:** Update the MySQL user to use `mysql_native_password`.

**Command:**
```sql
ALTER USER 'username'@'hostname' IDENTIFIED WITH mysql_native_password BY 'password';
```

### 4. Changes in Default SQL Modes
**Problem:** MySQL 8.0 has introduced new SQL modes that may affect how certain queries execute, especially those relying on loose settings.

**Example of Failing Query:**
```sql
SELECT * FROM attendance WHERE date_column = 'invalid_date';
```

**Solution:** Explicitly handle date validation or adjust SQL modes.

**Updated Query:**
```sql
SET sql_mode = '';
SELECT * FROM attendance WHERE date_column IS NOT NULL AND date_column = 'invalid_date';
```

### 5. Handling of NULL Values
**Problem:** MySQL 8.0 has stricter handling of NULL values in certain expressions.

**Example of Failing Query:**
```sql
SELECT * FROM attendance WHERE total_working_hours + 0;
```

**Solution:** Use `COALESCE` to handle NULL values.

**Updated Query:**
```sql
SELECT * FROM attendance WHERE COALESCE(total_working_hours, 0) + 0;
```

### 6. Indexing and Performance Changes
**Problem:** MySQL 8.0 has improved indexing which may affect how queries are optimized.

**Example of Failing Query:**
```sql
SELECT * FROM attendance WHERE driver_no = ? AND date_column = ?;
```

**Solution:** Ensure relevant indexes are created for the columns used in WHERE clauses.

**Command:**
```sql
CREATE INDEX idx_driver_no_date ON attendance(driver_no, date_column);
```

## Conclusion
Each of the identified issues must be addressed to ensure the application continues to function correctly after the upgrade to MySQL 8.0. The provided examples and solutions offer a starting point for updating the SQL queries in the TypeScript code. Testing should be conducted after making these changes to confirm that all functionalities work as expected.