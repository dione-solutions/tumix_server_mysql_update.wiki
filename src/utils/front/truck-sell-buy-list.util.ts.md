# Report on SQL Query Failures Due to Database Upgrade from MySQL 5.7 to 8.0

## Overview
After upgrading the SQL database from version 5.7 to 8.0, several queries within the TypeScript code have begun to fail. The primary issues arise from changes in SQL syntax and behavior, particularly related to the handling of `NULL` values, `JOIN` operations, and deprecated functions. Below is a detailed analysis of the failing queries, along with suggested modifications.

## Identified Issues and Solutions

### 1. Usage of `find_in_set`
**Problem**: The `find_in_set` function is still supported in MySQL 8.0; however, it can lead to performance issues and unexpected results when used with `NULL` values or empty strings.

**Mocked Example**:
```sql
find_in_set(from_prefecture_no, '')
```
**Solution**: Replace `find_in_set` with a more explicit condition or use the `IN` clause, ensuring it handles `NULL` values correctly.
```sql
from_prefecture_no IN (1, 2, 3) OR from_prefecture_no IS NULL
```

### 2. Handling of `NULL` in Conditions
**Problem**: The behavior of `NULL` in conditions has become stricter in MySQL 8.0. In some cases, comparisons that previously returned results may now yield `NULL`, leading to unexpected outcomes.

**Mocked Example**:
```sql
and (r.deletedAt > now() or r.deletedAt is null)
```
**Solution**: Use `IS NOT NULL` instead of `= NULL` to ensure that the condition works properly.
```sql
AND r.deletedAt IS NULL OR r.deletedAt > NOW()
```

### 3. `STRAIGHT_JOIN` Behavior
**Problem**: The `STRAIGHT_JOIN` keyword may not behave as expected in MySQL 8.0, especially if the optimizer is making different assumptions about the query structure.

**Mocked Example**:
```sql
STRAIGHT_JOIN office o ON o.office_no = q.created_office_no
```
**Solution**: Consider removing `STRAIGHT_JOIN` and allowing the optimizer to determine the best join order. Alternatively, ensure that the query is structured clearly to avoid ambiguity.
```sql
JOIN office o ON o.office_no = q.created_office_no
```

### 4. Use of `force index`
**Problem**: The `force index` hint may be ignored or behave differently in MySQL 8.0. This can lead to performance issues or unexpected results.

**Mocked Example**:
```sql
FORCE INDEX(PRIMARY)
```
**Solution**: Evaluate if the index hint is necessary and consider optimizing the query structure instead of forcing an index.
```sql
JOIN truck_detail d ON d.truck_detail_no = q.truck_detail_no
```

### 5. Date Handling with `DATE_ADD`
**Problem**: The behavior of date functions can change, particularly with respect to intervals. The syntax might need adjustments.

**Mocked Example**:
```sql
DATE_ADD(from_date, INTERVAL (case when from_time_type = 1 AND from_time_begin is null then '00:00:00' end) HOUR_SECOND)
```
**Solution**: Ensure that the interval is specified correctly and consider using `INTERVAL 0 HOUR` as a default if the condition is not met.
```sql
DATE_ADD(from_date, INTERVAL IFNULL(from_time_begin, 0) HOUR_SECOND)
```

### 6. `IFNULL` Function Behavior
**Problem**: The `IFNULL` function may behave differently when used in complex expressions.

**Mocked Example**:
```sql
IFNULL(n.priority_fare_amount, 0) + IFNULL(n.priority_charge_amount, 0)
```
**Solution**: Ensure that the logic is explicitly clear, possibly breaking down the expressions to avoid ambiguity.
```sql
COALESCE(n.priority_fare_amount, 0) + COALESCE(n.priority_charge_amount, 0)
```

### 7. Usage of `current_date`
**Problem**: The `current_date` function can yield different results based on the context in which it's called.

**Mocked Example**:
```sql
from_date > date_add(current_date(), INTERVAL -1 DAY)
```
**Solution**: Use `CURDATE()` instead of `current_date` for clarity and consistency.
```sql
from_date > DATE_ADD(CURDATE(), INTERVAL -1 DAY)
```

## Conclusion
The upgrade from MySQL 5.7 to 8.0 necessitates careful adjustments to SQL queries that were previously functioning correctly. Each identified issue has been documented with a mocked example and a suggested solution. It is essential to thoroughly test all modified queries to ensure they perform as expected in the new database environment.