# Report on SQL Queries Failing After Database Update from MySQL 5.7 to 8.0

## Overview
After upgrading from MySQL 5.7 to 8.0, several SQL queries in the `hr-alert-list.controller.ts` file may fail due to changes in SQL syntax, reserved keywords, or behavior differences in the new version. Below are the identified segments that may require updates.

---

## 1. Use of `GROUP BY` with non-aggregated columns

### Problem
MySQL 8.0 enforces stricter SQL standards. If any columns in the `SELECT` clause are not included in the `GROUP BY` clause, it will raise an error unless they are aggregated.

### Example
Assuming the following segment exists in the `HrComplianceAlertUtil.selectComplianceAlert` method:
```sql
SELECT employee_group, COUNT(*) FROM alerts GROUP BY employee_group
```
If there are additional columns in the `SELECT` clause not included in `GROUP BY`, it will fail.

### Fix
Ensure all selected columns are either included in the `GROUP BY` clause or wrapped in an aggregation function. For instance:
```sql
SELECT employee_group, COUNT(*) FROM alerts GROUP BY employee_group, other_column
```

---

## 2. Reserved Keywords
Some keywords have become reserved in MySQL 8.0. If any of the column names or table names in the SQL queries are reserved keywords, they will need to be escaped.

### Problem
If the column name `order` is used:
```sql
SELECT order FROM alerts
```
This will fail in MySQL 8.0.

### Fix
Escape reserved keywords using backticks:
```sql
SELECT `order` FROM alerts
```

---

## 3. JSON Data Types
MySQL 8.0 has improved support for JSON data types. If the code is working with JSON data, ensure it is using the correct functions.

### Problem
If the code is using older syntax or functions that are deprecated, it will lead to errors. For example:
```sql
SELECT JSON_EXTRACT(data, '$.key') FROM alerts
```
If `data` is not of type JSON, this will fail.

### Fix
Ensure that the data is of type JSON and utilize the updated functions:
```sql
SELECT JSON_UNQUOTE(JSON_EXTRACT(data, '$.key')) FROM alerts
```

---

## 4. Default Authentication Plugin
MySQL 8.0 uses a new default authentication plugin (`caching_sha2_password`). If the application is not compatible with this, it may fail to connect.

### Problem
If the application was using the old `mysql_native_password` plugin, connections may fail.

### Fix
Update the user account to use the old plugin:
```sql
ALTER USER 'username'@'host' IDENTIFIED WITH mysql_native_password BY 'password';
```

---

## Conclusion
These are some of the key areas where SQL queries may fail after upgrading from MySQL 5.7 to 8.0. Each identified issue comes with a mocked example and a proposed fix. It's crucial to thoroughly test all SQL queries in the application to ensure compatibility with the new database version. Further investigation into specific queries within `HrComplianceAlertUtil` and other utilities may be warranted to ensure no other issues arise.