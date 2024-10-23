# SQL Migration Report: Updating Queries for MySQL 8.0 Compatibility

## Overview

The migration from MySQL 5.7 to MySQL 8.0 introduces several changes that can affect existing SQL queries. This report identifies potential issues in the provided TypeScript code and suggests updates to ensure compatibility with the new database version.

## Identified Issues and Fixes

### 1. **Access Token Check**

#### Problem
The method `DriverDaoUtil.checkAccessToken` is used to verify the access token and retrieve the driver's number. If the query underlying this method relies on deprecated syntax or behavior, it may fail.

#### Mocked Example
**Old Query:**
```sql
SELECT driver_no FROM drivers WHERE access_token = ? AND deleted_flag = 0;
```

**Updated Query:**
Ensure that the `deleted_flag` is handled correctly and use `JSON` functions if needed for any JSON storage.

```sql
SELECT driver_no FROM drivers WHERE access_token = ? AND deleted_flag = 0;
```

#### Explanation
No major changes are needed here if the underlying logic is sound. However, ensure that JSON-related queries are updated if any JSON columns are used.

---

### 2. **Date Functions**

#### Problem
The code uses `moment` to manipulate dates. If any SQL queries are using MySQL's date functions, the syntax may need to be updated due to stricter SQL modes in MySQL 8.0.

#### Mocked Example
**Old Query:**
```sql
SELECT * FROM attendance WHERE DATE(work_start_time) = ? AND deleted_flag = 0;
```

**Updated Query:**
```sql
SELECT * FROM attendance WHERE DATE(work_start_time) = ? AND deleted_flag = 0;
```

#### Explanation
Ensure that the date comparisons are done correctly. MySQL 8.0 is stricter about date formats, so ensure you are passing the correct format.

---

### 3. **Ordering Queries**

#### Problem
The `ORDER BY` clauses in the queries may need to be explicitly defined to avoid any ambiguity, especially if multiple tables are involved.

#### Mocked Example
**Old Query:**
```sql
SELECT * FROM driving_info WHERE driver_no = ? ORDER BY start_datetime;
```

**Updated Query:**
```sql
SELECT * FROM driving_info WHERE driver_no = ? ORDER BY start_datetime ASC;
```

#### Explanation
Explicitly defining the order direction can help avoid issues in MySQL 8.0, where default behaviors may have changed.

---

### 4. **JSON Functions**

#### Problem
If any queries are utilizing JSON data types, ensure they are compatible with MySQL 8.0, which has enhanced JSON functions.

#### Mocked Example
**Old Query:**
```sql
SELECT JSON_EXTRACT(data, '$.key') FROM my_table WHERE id = ?;
```

**Updated Query:**
```sql
SELECT JSON_UNQUOTE(JSON_EXTRACT(data, '$.key')) FROM my_table WHERE id = ?;
```

#### Explanation
MySQL 8.0 requires the use of `JSON_UNQUOTE` to properly handle JSON values. Any JSON manipulation should be reviewed and updated accordingly.

---

### 5. **Handling NULL Values**

#### Problem
MySQL 8.0 has more strict handling of NULL values. Any queries that might involve NULL comparisons should be explicitly defined.

#### Mocked Example
**Old Query:**
```sql
SELECT * FROM work_info WHERE leaves_datetime IS NULL;
```

**Updated Query:**
```sql
SELECT * FROM work_info WHERE leaves_datetime IS NULL OR leaves_datetime = '';
```

#### Explanation
Ensure that NULL checks account for empty strings if applicable. This avoids potential issues with how NULL is interpreted in MySQL 8.0.

---

## Conclusion

The migration to MySQL 8.0 requires careful review of existing SQL queries to ensure compatibility. The issues identified in this report focus on access token checks, date functions, ordering, JSON handling, and NULL value comparisons. Each section provides a mocked example and explanation to guide the necessary updates. It is crucial to test each query thoroughly in the new environment to ensure proper functionality.