# SQL Query Update Report for Migration from MySQL 5.7 to 8.0

## Overview
This report outlines the SQL queries in the `custom-filter.util.ts` file that are failing due to the update from MySQL version 5.7 to 8.0. Each section includes a description of the problem, a mocked example, and a proposed solution.

---

## 1. Use of `NOW()` in Conditions
### Problem
The queries use `NOW()` to check for `deletedAt` timestamps. MySQL 8.0 enforces stricter rules on the use of functions in the `WHERE` clause which may lead to unexpected results.

### Example
```sql
AND ( fi.deletedAt IS NULL OR fi.deletedAt > now() )
```

### Solution
Replace `NOW()` with `CURRENT_TIMESTAMP` or use a parameterized value to ensure compatibility.

### Updated Query
```sql
AND ( fi.deletedAt IS NULL OR fi.deletedAt > CURRENT_TIMESTAMP )
```

---

## 2. Use of `CASE` Statements
### Problem
The use of `CASE` statements may lead to issues if not correctly structured, especially when combined with null checks. 

### Example
```sql
CASE
  WHEN cf.filter_type = 1 THEN "ドライバー"
  WHEN cf.filter_type = 2 THEN "車両"
  ELSE ""
END AS filter_type_name
```

### Solution
Ensure that the `CASE` statements are properly structured to handle all possible scenarios, including null checks.

### Updated Query
```sql
CASE
  WHEN cf.filter_type IS NULL THEN ""
  WHEN cf.filter_type = 1 THEN "ドライバー"
  WHEN cf.filter_type = 2 THEN "車両"
  ELSE ""
END AS filter_type_name
```

---

## 3. Use of `LIMIT` and `OFFSET`
### Problem
The use of `LIMIT` and `OFFSET` with bind parameters may cause issues in MySQL 8.0.

### Example
```sql
LIMIT $limit OFFSET $offset
```

### Solution
Use named parameters instead of positional parameters for `LIMIT` and `OFFSET`.

### Updated Query
```sql
LIMIT :limit OFFSET :offset
```
And bind the parameters accordingly:
```ts
let bind = {
  officeNo: sessionInfo.office_no,
  limit: limit,
  offset: offset
}
```

---

## 4. Implicit Joins with `NULL` Values
### Problem
The queries that rely on implicit checks for `NULL` values in joins may not behave as expected in MySQL 8.0.

### Example
```sql
LEFT OUTER JOIN filter_info AS fi ON fi.driver_no = d.driver_no AND fi.deletedAt IS NULL AND fi.driver_no IS NOT NULL
```

### Solution
Explicitly check for `NULL` values in the join condition to ensure compatibility.

### Updated Query
```sql
LEFT OUTER JOIN filter_info AS fi ON fi.driver_no = d.driver_no AND (fi.deletedAt IS NULL) AND (fi.driver_no IS NOT NULL)
```

---

## 5. Use of `DISTINCT` with `ORDER BY`
### Problem
Using `DISTINCT` with `ORDER BY` can lead to issues in MySQL 8.0 if the columns in the `ORDER BY` clause are not in the `SELECT` list.

### Example
```sql
SELECT DISTINCT u.user_no, u.first_name, ...
ORDER BY u.first_name_kana ...
```

### Solution
Ensure that all columns in the `ORDER BY` clause are also included in the `SELECT` list.

### Updated Query
```sql
SELECT DISTINCT
  u.user_no,
  u.first_name,
  u.first_name_kana,
  u.last_name,
  u.last_name_kana,
  u.deletedAt,
  0 AS check_flag
ORDER BY 
  u.first_name_kana IS NULL ASC,
  u.first_name_kana = '' ASC,
  u.first_name_kana ASC,
  u.last_name_kana IS NULL ASC,
  u.last_name_kana = '' ASC,
  u.last_name_kana ASC,
  u.user_no
```

---

## Conclusion
The above changes should ensure that the SQL queries in `custom-filter.util.ts` are compatible with MySQL 8.0. Each query has been analyzed for potential issues, and solutions have been proposed to address them. It's crucial to test these changes in a staging environment before deploying them to production to ensure that all functionalities are working as expected.