# Report on SQL Query Updates for MySQL 8.0 Compatibility

## Overview

The code provided utilizes SQL queries that may not be compatible with MySQL 8.0 due to several changes in SQL syntax, behavior, and reserved keywords. Below is a detailed report on potential issues and suggested updates for each SQL segment that might cause failures after the database upgrade.

---

## 1. Use of `IFNULL` Function

### Problem
The `IFNULL` function is used in various parts of the query to handle null values. While `IFNULL` is still supported in MySQL 8.0, it is recommended to use the `COALESCE` function for better compatibility and readability.

### Current Code Example
```sql
ifnull(a7.charge_amount, 0) a7_charge_amount
```

### Suggested Update
Change `IFNULL` to `COALESCE`:
```sql
COALESCE(a7.charge_amount, 0) AS a7_charge_amount
```

---

## 2. Use of Deprecated Keywords

### Problem
Some keywords in MySQL 5.7 have been deprecated or changed to reserved words in MySQL 8.0. For example, the keyword `USER` can conflict with the new user management features.

### Current Code Example
```sql
left join user u33 on u33.user_no = sc12.user_no and u33.office_no = sc12.office_no
```

### Suggested Update
Encapsulate the `user` keyword in backticks to avoid conflicts:
```sql
LEFT JOIN `user` u33 ON u33.user_no = sc12.user_no AND u33.office_no = sc12.office_no
```

---

## 3. Use of `STR_TO_DATE` with Non-Standard Formats

### Problem
The `STR_TO_DATE` function is used to convert strings to date formats. Ensure that the date formats used are compliant with MySQL 8.0 standards, as discrepancies might cause errors.

### Current Code Example
```sql
AND (STR_TO_DATE(:tf_datetime_sc, '%Y-%m-%d') <= start_datetime AND start_datetime <= STR_TO_DATE(:tt_datetime_sc, '%Y-%m-%d'))
```

### Suggested Update
Make sure to validate input dates and consider using `CAST` or `DATE` functions for better performance:
```sql
AND (CAST(:tf_datetime_sc AS DATE) <= start_datetime AND start_datetime <= CAST(:tt_datetime_sc AS DATE))
```

---

## 4. Use of `MIN` and `MAX` Functions in Subqueries

### Problem
The subqueries using `MIN` or `MAX` functions can lead to performance issues. MySQL 8.0 introduces new optimizations, but ensure that the indexes are appropriately set for these queries.

### Current Code Example
```sql
AND clpT15.load_sort_no = (
    SELECT MIN(load_sort_no)
    FROM cargo_load_place clp16
    WHERE clp16.cargo_no = in1.cargo_no
    AND clp16.load_place_type = 1
)
```

### Suggested Update
Consider using `JOIN` instead of subqueries for better performance, especially in large datasets. 
```sql
LEFT JOIN (
    SELECT cargo_no, MIN(load_sort_no) AS min_load_sort_no
    FROM cargo_load_place
    WHERE load_place_type = 1
    GROUP BY cargo_no
) AS clp_min ON clp_min.cargo_no = in1.cargo_no
```

---

## 5. Handling of JSON Data Types

### Problem
MySQL 8.0 introduces better support for JSON data types. If any of the tables involve JSON columns, ensure that the JSON functions are used correctly.

### Current Code Example
If any JSON columns are being queried, ensure to handle them with JSON functions.

### Suggested Update
Use JSON functions like `JSON_EXTRACT` or `JSON_UNQUOTE` to manipulate JSON data:
```sql
JSON_UNQUOTE(JSON_EXTRACT(column_name, '$.key')) AS extracted_value
```

---

## Conclusion

The above queries and issues represent common areas where incompatibilities may arise when upgrading from MySQL 5.7 to 8.0. It is crucial to thoroughly test the updated queries in a staging environment before deploying them to production.

Ensure that all SQL queries are reviewed for compatibility with MySQL 8.0 standards, and consider implementing best practices to optimize performance and maintainability.