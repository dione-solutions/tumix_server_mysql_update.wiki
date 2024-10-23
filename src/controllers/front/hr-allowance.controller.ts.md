# SQL Update Report for Migration from MySQL 5.7 to 8.0

## Introduction

This report identifies potential issues in the TypeScript code due to the upgrade from MySQL 5.7 to 8.0. The changes in SQL syntax, default settings, and reserved keywords in the new version may lead to failures in existing queries. Below are the identified issues, along with examples and solutions.

## Identified Issues

### 1. Reserved Keywords

#### Problem
In MySQL 8.0, some previously non-reserved keywords may now be reserved. If any of the column names or table names in your SQL queries match these keywords, it could lead to syntax errors.

#### Example
If `sort_no` or `update` were to be treated as reserved keywords, a query like:
```sql
UPDATE allowance_master SET sort_no = :sort_no WHERE id = :id;
```
would fail.

#### Solution
Always enclose column names and table names in backticks (`` ` ``) to avoid conflicts with reserved keywords.

**Updated Query Example:**
```sql
UPDATE `allowance_master` SET `sort_no` = :sort_no WHERE `id` = :id;
```

---

### 2. Default SQL Modes

#### Problem
MySQL 8.0 introduces stricter SQL modes by default, which may affect queries that do not conform to these standards. For example, the `NO_ZERO_DATE` mode will reject any dates that are not valid.

#### Example
A query that inserts a date could fail if it tries to insert a zero date:
```sql
INSERT INTO allowance_master (created_at) VALUES ('0000-00-00 00:00:00');
```

#### Solution
Ensure that all date fields are populated with valid dates. Modify the application logic to handle default dates appropriately.

**Updated Query Example:**
```sql
INSERT INTO allowance_master (created_at) VALUES (NOW());
```

---

### 3. JSON Data Type Changes

#### Problem
If any of the queries rely on JSON functions or data types, there could be changes in behavior or new requirements in MySQL 8.0.

#### Example
Using the JSON data type improperly can lead to errors. For instance, if the application tries to insert a malformed JSON string:
```sql
INSERT INTO allowance_master (json_data) VALUES ('{key: value}');
```

#### Solution
Always validate JSON data before inserting it into the database.

**Updated Query Example:**
```sql
INSERT INTO allowance_master (json_data) VALUES ('{"key": "value"}');
```

---

### 4. Changes in Authentication Plugin

#### Problem
MySQL 8.0 uses a new default authentication plugin (`caching_sha2_password`). If the application is not configured to use this plugin, it may lead to connection issues.

#### Example
If the user account is created with the new plugin and the application still uses an older version of the MySQL client, it may fail to connect.

#### Solution
Update the MySQL client library used by the application, or change the authentication method of the MySQL user back to the older method.

**Updated User Creation Example:**
```sql
CREATE USER 'user'@'host' IDENTIFIED WITH mysql_native_password BY 'password';
```

---

### 5. Performance Schema Changes

#### Problem
Changes in the Performance Schema might affect how certain queries are monitored or logged, potentially leading to unexpected behavior in performance-related queries.

#### Example
If the application relies on certain performance metrics that have been moved or renamed, this could introduce issues.

#### Solution
Review the Performance Schema documentation for MySQL 8.0 and adjust any queries that rely on specific metrics.

**Updated Query Example:**
If previously querying:
```sql
SELECT * FROM performance_schema.events_waits_summary_global_by_event_name;
```
Verify if the table structure or available columns remain the same.

---

## Conclusion

The migration from MySQL 5.7 to 8.0 introduces several changes that can affect the existing queries in the code. It is essential to review all SQL queries for compliance with the new version's syntax, reserved keywords, and stricter SQL modes. By following the recommendations and updating the queries accordingly, the application should function correctly with MySQL 8.0.