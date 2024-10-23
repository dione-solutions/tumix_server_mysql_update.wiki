# SQL Update Report for TypeScript Code

## Overview
This report identifies SQL queries within the TypeScript code that may fail due to the update from MySQL version 5.7 to version 8.0. The changes in SQL syntax, behavior, and default settings in version 8.0 could lead to issues in the existing code. Each identified issue is explained, along with a suggested fix and a mocked example.

## Identified Issues and Suggested Fixes

### 1. Use of `NULL` in Queries
#### Problem
The previous version of MySQL allowed certain operations or comparisons with `NULL` where the behavior could be more lenient. In MySQL 8.0, stricter checks may lead to unexpected behavior, especially in cases involving `NULL` comparisons.

#### Example
```sql
where (u.deletedAt > now() or u.deletedAt is null)
```

#### Suggested Fix
Ensure that `NULL` checks are explicitly handled using `IS NULL` or `IS NOT NULL` instead of using comparison operators.

#### Updated Query
```sql
where (u.deletedAt IS NULL OR u.deletedAt > now())
```

---

### 2. Use of `IFNULL` and `NULLIF`
#### Problem
In MySQL 8.0, the use of `IFNULL` and similar functions should be carefully checked. They may behave differently based on how they interact with other functions or data types.

#### Example
```sql
then ifnull(q.priority_fare_amount, 0) + ifnull(q.priority_charge_amount, 0)
```

#### Suggested Fix
Consider using `COALESCE` which is more standard and often recommended over `IFNULL`.

#### Updated Query
```sql
then COALESCE(q.priority_fare_amount, 0) + COALESCE(q.priority_charge_amount, 0)
```

---

### 3. Use of `LIMIT` with Variables
#### Problem
The syntax for using `LIMIT` with variables has changed in MySQL 8.0. The previous version allowed `$variable` syntax directly in the query, but this may not be supported in the same way.

#### Example
```sql
limit $offset , $limit
```

#### Suggested Fix
Use parameterized queries correctly with named placeholders.

#### Updated Query
```sql
LIMIT :offset, :limit
```

---

### 4. Implicit Casting and Comparison
#### Problem
MySQL 8.0 has stricter type checks and may not implicitly cast types. This can lead to errors when comparing different data types.

#### Example
```sql
where n.offer_user_no = $user_no
```

#### Suggested Fix
Ensure that both sides of the comparison are of the same type explicitly.

#### Updated Query
```sql
where n.offer_user_no = CAST($user_no AS UNSIGNED)
```

---

### 5. Handling of `deletedAt` and Soft Deletes
#### Problem
The handling of soft deletes may be affected by changes in MySQL 8.0, especially if the `deletedAt` field is involved in complex queries.

#### Example
```sql
and (n.deletedAt > now() or n.deletedAt is null)
```

#### Suggested Fix
Refactor to ensure that soft deletes are consistently applied across the application.

#### Updated Query
```sql
and (n.deletedAt IS NULL OR n.deletedAt > now())
```

---

### 6. Use of `UNION` and `ORDER BY`
#### Problem
The behavior of `ORDER BY` in `UNION` queries may not yield the expected results if not handled correctly.

#### Example
```sql
order by notify_max_time is null, notify_max_time DESC
```

#### Suggested Fix
Ensure that the sorting logic is explicitly defined and does not rely on implicit behavior.

#### Updated Query
```sql
order by (notify_max_time IS NULL) ASC, notify_max_time DESC
```

---

## Conclusion
The transition from MySQL version 5.7 to 8.0 requires careful attention to SQL queries, particularly regarding NULL handling, type casting, and syntax for LIMIT and UNION operations. By implementing the suggested fixes, the code can be updated to work correctly with the new database version, ensuring functionality and performance remain intact.