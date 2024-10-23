# SQL Query Upgrade Report for MySQL 8.0

## Overview

This report identifies SQL queries in the TypeScript code that may fail due to changes in MySQL from version 5.7 to 8.0. The main areas of concern include the use of reserved words, changes in the handling of NULL values, and deprecated functions. Each identified issue includes a description of the problem, a mocked example, and guidance on how to update the query.

## Identified Issues

### 1. Use of `now()`

#### Problem Description
In MySQL 8.0, the `now()` function is still supported, but its behavior can change based on the SQL mode. If the SQL mode is set to strict or includes `NO_ZERO_DATE`, it might lead to unexpected results.

#### Example
```sql
AND (u.deletedAt > now() OR u.deletedAt IS NULL)
```

#### Updated Query
Replace `now()` with `CURRENT_TIMESTAMP`, which is more explicit and less likely to cause issues under strict SQL modes.

```sql
AND (u.deletedAt > CURRENT_TIMESTAMP OR u.deletedAt IS NULL)
```

---

### 2. Use of `IFNULL()`

#### Problem Description
The `IFNULL()` function is supported, but it is recommended to use `COALESCE()` instead for better compatibility and readability.

#### Example
```sql
IFNULL((SELECT ua.role FROM user_authority ua ...), 0)
```

#### Updated Query
Replace `IFNULL()` with `COALESCE()`.

```sql
COALESCE((SELECT ua.role FROM user_authority ua ...), 0)
```

---

### 3. Reserved Words

#### Problem Description
In MySQL 8.0, certain keywords may have become reserved words. For example, `user` and `role` could lead to syntax errors if used as table or column names without proper escaping.

#### Example
```sql
SELECT ua.role FROM user_authority ua ...
```

#### Updated Query
Use backticks to escape reserved words.

```sql
SELECT ua.`role` FROM `user_authority` ua ...
```

---

### 4. Handling of `NULL` Values

#### Problem Description
Changes in how MySQL handles `NULL` values might lead to unexpected results, particularly in comparisons and aggregations.

#### Example
```sql
WHERE (rg.deletedAt > now() OR rg.deletedAt IS NULL)
```

#### Updated Query
Explicitly check for `NULL` values first to avoid potential issues.

```sql
WHERE rg.deletedAt IS NULL OR rg.deletedAt > CURRENT_TIMESTAMP
```

---

### 5. `GROUP_CONCAT` Behavior

#### Problem Description
In MySQL 8.0, the default maximum length for the result of `GROUP_CONCAT()` has changed. If the result exceeds this limit, it will be truncated without warning.

#### Example
```sql
SELECT GROUP_CONCAT(oso.service_option_no) FROM office_service_option oso ...
```

#### Updated Query
Set a higher limit for `GROUP_CONCAT()` if necessary.

```sql
SET SESSION group_concat_max_len = 1000000;  -- Adjust as needed
SELECT GROUP_CONCAT(oso.service_option_no) FROM office_service_option oso ...
```

---

### 6. JSON Functions

#### Problem Description
If the code uses JSON functions, ensure that they are compatible with MySQL 8.0, as there were changes in JSON data handling.

#### Example
```sql
SELECT JSON_EXTRACT(data, '$.field') FROM my_table ...
```

#### Updated Query
Check for compatibility and use the new functions if applicable.

```sql
SELECT JSON_UNQUOTE(JSON_EXTRACT(data, '$.field')) FROM my_table ...
```

---

## Conclusion

The above issues highlight potential pitfalls when upgrading from MySQL 5.7 to 8.0. Each identified query should be updated as per the recommendations to ensure compatibility with the new database version. Testing should be performed after making these updates to validate that the application behaves as expected.