# SQL Query Update Report for TypeScript Code

## Overview
The migration of the SQL database from version 5.7 to 8.0 introduces several changes that can affect existing queries. This report identifies segments of the TypeScript code that are likely to fail due to these updates, describes the problems, and suggests modifications to ensure compatibility with the new database version.

## Identified Issues

### 1. Use of `$` Prefix for Bind Variables
**Affected Queries:**
- `deleteAuthority`
- `insertAuthority`

**Problem:**
In MySQL 8.0, the use of `$` prefix for bind parameters in queries is no longer supported. Instead, named parameters should be prefixed with `:`.

**Current Query Example:**
```sql
UPDATE
    user_authority
SET
    deletedAt = now()
WHERE
    user_no = $userNo
    AND deletedAt IS NULL
```

**Updated Query:**
```sql
UPDATE
    user_authority
SET
    deletedAt = now()
WHERE
    user_no = :userNo
    AND deletedAt IS NULL
```

### 2. Use of `LIMIT` in Subqueries
**Affected Queries:**
- The subqueries in the `searchUser` method.

**Problem:**
Using `LIMIT` with a `SELECT` statement in a subquery can lead to issues if the outer query expects a single value. MySQL 8.0 is stricter about returning multiple rows from subqueries that are supposed to return a single value.

**Current Query Example:**
```sql
(SELECT createdAt FROM login_history WHERE login_history.user_no = u1.user_no AND (login_history.deletedAt > now() OR login_history.deletedAt IS NULL) ORDER BY login_history.createdAt ASC LIMIT 0, 1)
```

**Updated Query:**
Consider using an aggregation function like `MIN` or `MAX` to ensure the subquery always returns a single value.
```sql
(SELECT MIN(createdAt) FROM login_history WHERE login_history.user_no = u1.user_no AND (login_history.deletedAt > now() OR login_history.deletedAt IS NULL))
```

### 3. Handling of `deletedAt` Column
**Affected Queries:**
- All queries that reference the `deletedAt` column.

**Problem:**
The handling of the `deletedAt` column should utilize the new features of MySQL 8.0, such as using `CURRENT_TIMESTAMP` instead of `now()`, which is recommended for clarity.

**Current Query Example:**
```sql
AND (login_history.deletedAt > now() OR login_history.deletedAt IS NULL)
```

**Updated Query:**
```sql
AND (login_history.deletedAt > CURRENT_TIMESTAMP OR login_history.deletedAt IS NULL)
```

### 4. Use of `IFNULL`
**Affected Queries:**
- The use of `IFNULL` in various parts of the queries.

**Problem:**
While `IFNULL` is still valid, it is recommended to use `COALESCE` in MySQL 8.0 for better readability and compatibility.

**Current Query Example:**
```sql
IFNULL((SELECT ua.role FROM user_authority ua ...), 0) administrator
```

**Updated Query:**
```sql
COALESCE((SELECT ua.role FROM user_authority ua ...), 0) administrator
```

## Summary of Changes
To ensure compatibility with MySQL 8.0, the following changes should be made across the code:
1. Replace `$` with `:` for bind parameters.
2. Use single-value-returning constructs in subqueries.
3. Replace `now()` with `CURRENT_TIMESTAMP`.
4. Replace `IFNULL` with `COALESCE`.

## Mocked Example
Here's a mocked example demonstrating the changes:

### Original Code Snippet
```sql
const sql = `
    UPDATE
        user_authority
    SET
        deletedAt = now()
    WHERE
        user_no = $userNo
        AND deletedAt IS NULL
`;
```

### Updated Code Snippet
```sql
const sql = `
    UPDATE
        user_authority
    SET
        deletedAt = CURRENT_TIMESTAMP
    WHERE
        user_no = :userNo
        AND deletedAt IS NULL
`;
```

## Conclusion
These modifications will help ensure that the SQL queries in the TypeScript code are compatible with MySQL 8.0, thereby preventing runtime errors and ensuring the continued functionality of the application. It is recommended to thoroughly test each query after making these updates.