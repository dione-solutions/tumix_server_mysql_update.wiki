# SQL Queries Update Report for MySQL 8.0 Compatibility

## Overview

After upgrading the database from MySQL 5.7 to MySQL 8.0, certain SQL queries in the provided TypeScript code may fail due to deprecated functionalities, changes in default behaviors, or stricter SQL standards. Below, we will identify the problematic segments of the SQL code, describe the issues, and propose solutions along with mocked examples.

---

## 1. **Use of `NOW()` in Conditions**

### Problem
The use of `NOW()` in conditions may lead to issues if the server time changes, leading to inconsistent results. MySQL 8.0 has introduced stricter checks on date and time functions.

### Mocked Example
```sql
WHERE (u.deletedAt > NOW() OR u.deletedAt IS NULL)
```

### Solution
Replace `NOW()` with a parameterized value passed through the application to maintain consistency across queries.

### Updated Query
```sql
WHERE (u.deletedAt > :current_time OR u.deletedAt IS NULL)
```
In the replacements object, you would add:
```javascript
current_time: new Date()
```

---

## 2. **Subqueries with `LIMIT` and `ORDER BY`**

### Problem
In MySQL 8.0, subqueries that use `LIMIT` and `ORDER BY` may result in errors if they are not properly structured. The parsing of these queries has become more stringent.

### Mocked Example
```sql
SELECT clpMIN.cargo_load_place_no
FROM cargo_load_place clpMIN
WHERE clpMIN.cargo_no = q.cargo_no
AND (clpMIN.deletedAt > NOW() OR clpMIN.deletedAt IS NULL)
ORDER BY clpMIN.load_sort_no ASC
LIMIT 1
```

### Solution
Ensure that the subquery returns a single value without ambiguity. Consider using `ROW_NUMBER()` or a similar function.

### Updated Query
```sql
SELECT clpMIN.cargo_load_place_no
FROM (
    SELECT clpMIN.cargo_load_place_no,
           ROW_NUMBER() OVER (ORDER BY clpMIN.load_sort_no ASC) as row_num
    FROM cargo_load_place clpMIN
    WHERE clpMIN.cargo_no = q.cargo_no
    AND (clpMIN.deletedAt > :current_time OR clpMIN.deletedAt IS NULL)
) as clpMIN
WHERE row_num = 1
```

---

## 3. **Handling of `IFNULL()` Function**

### Problem
The `IFNULL()` function may not work as expected if the underlying data types have changed or if it is used in the wrong context. MySQL 8.0 has introduced stricter type-checking.

### Mocked Example
```sql
IFNULL(n.priority_fare_amount, 0) + IFNULL(n.priority_charge_amount, 0)
```

### Solution
Ensure that the values being passed to `IFNULL()` are of compatible types.

### Updated Query
```sql
COALESCE(n.priority_fare_amount, 0) + COALESCE(n.priority_charge_amount, 0)
```
Using `COALESCE()` is often preferred as it can handle multiple null checks more gracefully.

---

## 4. **`UNION` Queries with Different Column Counts**

### Problem
In MySQL 8.0, if the `UNION` queries do not have the same number of columns, it will throw an error. 

### Mocked Example
```sql
UNION
SELECT
    'Listen' SellBuyListen,
    n.updatedAt nego_updatedAt, --  ... other columns
```

### Solution
Ensure that all queries within the `UNION` return the same number of columns and that the data types align.

### Updated Query
Make sure to return the same number of fields in both queries.

---

## 5. **Deprecated SQL Modes**

### Problem
Some SQL modes may be deprecated or behave differently in MySQL 8.0. This can lead to unexpected results or errors.

### Mocked Example
The `ONLY_FULL_GROUP_BY` mode may lead to issues with aggregation queries.

### Solution
You can either adjust your SQL to comply with the new modes or change the session SQL mode (not recommended).

### Updated Query
Ensure that all columns in the `SELECT` list are either aggregated or included in the `GROUP BY` clause.

---

## Conclusion

The upgrade from MySQL 5.7 to 8.0 requires careful attention to SQL queries due to changes in functionality and stricter compliance. The above sections outline the necessary adjustments needed to ensure compatibility. It is crucial to test each updated query thoroughly to validate that they perform as expected in the new environment.