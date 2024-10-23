# SQL Query Migration Report for MySQL 8.0

## Overview
This report identifies SQL queries in the provided TypeScript code that are likely to fail due to changes in MySQL from version 5.7 to version 8.0. The report includes a description of the problem for each query, along with a mocked example and suggestions for updates to ensure compatibility with the new database version.

---

### 1. **Use of `now()` in Conditions**

#### Problem
The use of `now()` for checking `deletedAt` timestamps may not work as expected in MySQL 8.0. The new version introduces stricter handling of `NULL` values and comparisons with timestamps.

#### Example
```sql
AND (tns.deletedAt > now() OR tns.deletedAt IS NULL)
```

#### Solution
Replace `now()` with `CURRENT_TIMESTAMP` for better clarity and ensure it works under various server configurations.

#### Updated Query
```sql
AND (tns.deletedAt > CURRENT_TIMESTAMP OR tns.deletedAt IS NULL)
```

---

### 2. **Use of `IFNULL` and `NULL` Checks**

#### Problem
The use of `IFNULL` may lead to unexpected behavior with `NULL` values in MySQL 8.0. The handling of `NULL` and default values has become more explicit.

#### Example
```sql
IFNULL(drb.over_time, '00:00:00')
```

#### Solution
Use the `COALESCE` function instead, which is more versatile and preferred in MySQL 8.0.

#### Updated Query
```sql
COALESCE(drb.over_time, '00:00:00')
```

---

### 3. **String Concatenation with `CONCAT`**

#### Problem
The `CONCAT` function may behave differently under certain conditions. While it is still supported, MySQL 8.0 has introduced the `||` operator for string concatenation, which may lead to confusion.

#### Example
```sql
CONCAT( CONCAT( t.truck_number_1, '' ), t.truck_number_2 ) AS full_truck_number
```

#### Solution
Keep using `CONCAT` for clarity, but ensure that no implicit conversions are happening.

#### Updated Query
```sql
CONCAT(t.truck_number_1, t.truck_number_2) AS full_truck_number
```

---

### 4. **Use of `UNION` with Different Column Types**

#### Problem
Using `UNION` with different data types in MySQL 8.0 may lead to errors. Ensure that both queries return the same data types for each column.

#### Example
```sql
UNION
SELECT
  tns.truck_number_setting_no,
  tns.carry_supplier_name AS corporation_name, -- different types
```

#### Solution
Make sure to explicitly cast types if necessary.

#### Updated Query
```sql
UNION
SELECT
  CAST(tns.truck_number_setting_no AS UNSIGNED) AS truck_number_setting_no,
  CAST(tns.carry_supplier_name AS CHAR) AS corporation_name,
```

---

### 5. **Use of `IN` with Subqueries**

#### Problem
Using `IN` with subqueries that return multiple columns may cause issues. MySQL 8.0 has stricter rules around subquery results.

#### Example
```sql
AND t.driver_no IN (SELECT driver_no FROM drivers)
```

#### Solution
Ensure the subquery returns a single column.

#### Updated Query
```sql
AND t.driver_no IN (SELECT DISTINCT driver_no FROM drivers)
```

---

### 6. **Deprecated Features**

#### Problem
Some features and functions may be deprecated in MySQL 8.0. For example, using `GROUP BY` without explicit column references can lead to errors.

#### Example
```sql
GROUP BY driver_no
```

#### Solution
Always list the columns explicitly in `GROUP BY` to avoid ambiguity.

#### Updated Query
```sql
GROUP BY drb.driver_no, drb.driving_date
```

---

## Conclusion
The queries in the provided TypeScript code require updates to align with the changes introduced in MySQL 8.0. By addressing the issues highlighted above, the application will maintain its functionality and performance in the new database environment. It is recommended to test each updated query in a staging environment before deploying to production to ensure compatibility and correctness.