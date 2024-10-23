# SQL Upgrade Report: Migration from MySQL 5.7 to 8.0

## Overview
The transition from MySQL 5.7 to 8.0 introduces several changes that may affect existing SQL queries within the application. This report identifies potential issues within the provided TypeScript code and suggests necessary updates to ensure compatibility with MySQL 8.0.

## Identified Issues and Suggested Fixes

### 1. SQL Modes and Strict Mode Behavior
**Problem**: MySQL 8.0 has stricter SQL modes by default. This can lead to issues with queries that rely on implicit data type conversions or allow NULL values where they should not.

**Example**:
```sql
INSERT INTO request_group (name, sort_no) VALUES ('Group A', NULL);
```
**Fix**: Ensure that all fields receiving values in an `INSERT` statement have appropriate non-null values or modify the table schema to allow NULLs explicitly.

### 2. Deprecation of the `GROUP BY` Implicit Behavior
**Problem**: In MySQL 8.0, the implicit grouping behavior is deprecated. Queries that utilize non-aggregated columns in `SELECT` without being included in `GROUP BY` may fail.

**Example**:
```sql
SELECT office_no, COUNT(*) FROM request_groups GROUP BY office_no;
```
**Fix**: Ensure that all selected columns are either aggregated or included in the `GROUP BY` clause.

### 3. Changes in JSON Functions
**Problem**: MySQL 8.0 introduces new JSON functions and modifies existing ones. If any queries manipulate JSON data, they may require updates.

**Example**:
```sql
SELECT JSON_EXTRACT(data, '$.field') FROM request_groups;
```
**Fix**: Review the use of JSON functions and ensure they align with the updated syntax and behavior in MySQL 8.0. For instance, consider using `JSON_UNQUOTE` if you need to retrieve unquoted strings.

### 4. New Default Authentication Plugin
**Problem**: MySQL 8.0 uses `caching_sha2_password` as the default authentication plugin, which may not be compatible with older client libraries.

**Fix**: Update the database connection settings to use `mysql_native_password` if the client does not support the new authentication method:
```sql
ALTER USER 'username'@'host' IDENTIFIED WITH mysql_native_password BY 'password';
```

### 5. Changes in the `LIMIT` Clause Behavior
**Problem**: The behavior of the `LIMIT` clause has been modified. This may particularly affect queries that use `LIMIT` with `OFFSET`.

**Example**:
```sql
SELECT * FROM request_groups LIMIT 10 OFFSET 5;
```
**Fix**: Ensure that the use of `LIMIT` and `OFFSET` adheres to the new syntax and confirm that the logic remains intact.

### 6. Reserved Words
**Problem**: New reserved words have been introduced in MySQL 8.0. If any of the queries use these words as identifiers without proper escaping, they will fail.

**Example**:
If `user` becomes a reserved word:
```sql
SELECT * FROM user;
```
**Fix**: Escape reserved words using backticks:
```sql
SELECT * FROM `user`;
```

### 7. Changes in Default Collation
**Problem**: The default collation has changed to `utf8mb4_0900_ai_ci`, which can affect string comparisons and sorting.

**Fix**: Explicitly define the collation in your queries to maintain consistency:
```sql
SELECT * FROM request_groups WHERE name = 'Group A' COLLATE utf8mb4_general_ci;
```

## Conclusion
The migration from MySQL 5.7 to 8.0 involves several changes that may impact existing SQL queries. It is essential to review and update the SQL logic in the TypeScript code to ensure compatibility with the new version. The suggested fixes provided in this report should be implemented to prevent runtime errors and maintain the integrity of the application's database interactions.