# SQL Migration Report: Issues with TypeScript Code After Database Update from MySQL 5.7 to 8.0

## Overview
This report identifies SQL queries in the provided TypeScript code that may fail due to changes in MySQL from version 5.7 to 8.0. It includes a description of the problem for each failing query, a mocked example, and an explanation of how to update the queries to work with the new database version.

## Identified Issues

### 1. Use of `NOW()` in `deletedAt` and `updatedAt` Fields

**Problem:**
In MySQL 8.0, the handling of default values for `TIMESTAMP` and `DATETIME` columns has changed. Using `NOW()` as a value for columns may lead to unexpected behavior, especially if the server's timezone differs from the application's timezone.

**Affected Queries:**
- `deleteMailGroup`
- `deleteLogicMailGroupUser`

**Mocked Example:**
```sql
var updData = {
    deletedAt: sequelize.fn('NOW'), // This may cause issues
    updated_user_no: userNo,
    updatedAt: sequelize.fn('NOW') // Same issue here
}
```

**Solution:**
Instead of using `NOW()`, use `sequelize.literal('CURRENT_TIMESTAMP')` to ensure proper handling of the current timestamp.

**Updated Example:**
```ts
var updData = {
    deletedAt: sequelize.literal('CURRENT_TIMESTAMP'),
    updated_user_no: userNo,
    updatedAt: sequelize.literal('CURRENT_TIMESTAMP')
}
```

### 2. Handling of `NULL` Values in `WHERE` Clauses

**Problem:**
MySQL 8.0 has introduced stricter handling of NULL values in comparisons. Queries that depend on checking against NULL values may behave differently.

**Affected Queries:**
- `selectMailGroupList`
- `selectMailGroupUserList`

**Mocked Example:**
```sql
and (u.deletedAt > now() or u.deletedAt is null) // This may yield unexpected results
```

**Solution:**
Use `IS NULL` explicitly in the `WHERE` clause for clarity and to ensure compatibility with the new version.

**Updated Example:**
```sql
and (u.deletedAt > CURRENT_TIMESTAMP or u.deletedAt IS NULL)
```

### 3. Use of `UNION ALL` Without Proper Indexing

**Problem:**
Performance issues may arise when using `UNION ALL` if the underlying tables are not indexed correctly. MySQL 8.0 has optimizations that may affect the performance of such queries.

**Affected Queries:**
- `selectMailGroupList`
- `selectMailGroupUserList`

**Mocked Example:**
```sql
union all
select
    mgu.mail_group_no as mail_group_no
from
    mail_group_user mgu
```

**Solution:**
Ensure that the columns used in the `JOIN` and `WHERE` clauses are indexed. Additionally, consider using `UNION` if duplicates are not a concern, as it may leverage MySQL's optimizations.

**Updated Example:**
```sql
-- Ensure proper indexing on mail_group_user.mail_group_no before running this query
```

### 4. Implicit Type Conversions

**Problem:**
Implicit type conversions may fail in MySQL 8.0, particularly where strict SQL mode is enabled. Ensure that all comparisons are made between compatible types.

**Affected Queries:**
- Various queries using comparisons with `NULL`, `0`, and other types.

**Mocked Example:**
```sql
and (mgu.user_no is null or mgu.user_no = 0) // Implicit conversion might fail
```

**Solution:**
Explicitly cast values when necessary to ensure compatibility.

**Updated Example:**
```sql
and (mgu.user_no IS NULL OR mgu.user_no = CAST(0 AS UNSIGNED))
```

## Conclusion
The provided TypeScript code contains several SQL queries that may fail or behave unexpectedly after the upgrade to MySQL 8.0. The identified issues primarily revolve around the handling of timestamps, NULL comparisons, performance optimizations with `UNION ALL`, and implicit type conversions. By implementing the suggested updates, the code should work seamlessly with the new database version.