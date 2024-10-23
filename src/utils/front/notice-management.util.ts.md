# SQL Queries Update Report for Migration from MySQL 5.7 to 8.0

## Overview
After upgrading the SQL database from version 5.7 to 8.0, several queries in the TypeScript code are failing due to changes in SQL syntax, reserved words, and behavior. This report identifies the specific SQL queries that are causing issues and provides guidance on how to update them for compatibility with MySQL 8.0.

### 1. **Direct SQL Queries with Variables**

#### Issue
In the `existNotice` method, the SQL query uses a variable placeholder `$notice_no`, which is not compatible with MySQL 8.0 without proper binding. MySQL has introduced stricter rules regarding the use of variables and placeholders.

#### Current Code
```typescript
let sql = `SELECT nt.notice_no FROM notice as nt
WHERE nt.notice_no=$notice_no
AND nt.deletedAt IS NULL`;
```

#### Updated Code
Use `?` for binding parameters directly in the query:
```typescript
let sql = `SELECT nt.notice_no FROM notice as nt
WHERE nt.notice_no = ?
AND nt.deletedAt IS NULL`;
```
And bind the values accordingly:
```typescript
let bind = [notice_no];
```

### 2. **Handling of LIMIT with OFFSET**

#### Issue
The use of `LIMIT` with an offset in MySQL 8.0 requires the correct syntax. If `offset` is not defined, it can lead to unexpected behavior.

#### Current Code
```typescript
if (limit) {
    if (offset) {
        limit_cond = ` LIMIT ${offset}, ${limit}`
    } else {
        limit_cond = ` LIMIT ${limit}`
    }
}
```

#### Updated Code
Modify the limit condition to ensure that the offset is properly handled:
```typescript
if (limit) {
    limit_cond = ` LIMIT ${offset || 0}, ${limit}`;
}
```

### 3. **Subqueries and COUNT**

#### Issue
The subquery used in the `selectNotice` method to count management files may be affected by MySQL's changes in handling subqueries. This can lead to performance issues or unexpected results.

#### Current Code
```typescript
(SELECT COUNT(mf.management_file_no) FROM management_file as mf WHERE mf.notice_no= nt.notice_no AND mf.deletedAt IS NULL) as count_img
```

#### Updated Code
Consider using a `LEFT JOIN` instead of a subquery for better performance and compatibility:
```sql
LEFT JOIN (
    SELECT notice_no, COUNT(management_file_no) as count_img 
    FROM management_file 
    WHERE deletedAt IS NULL 
    GROUP BY notice_no
) as mf ON mf.notice_no = nt.notice_no
```

### 4. **Using Sequelize's Query Binding**

#### Issue
In multiple queries, the code could benefit from Sequelize's built-in query binding to prevent SQL injection and ensure compatibility.

#### Current Code Example
```typescript
sequelize
    .query(sql, {
        type: QueryTypes.SELECT
        //bind: bind,
    })
```

#### Updated Code
Always utilize the `bind` option when executing queries:
```typescript
sequelize
    .query(sql, {
        type: QueryTypes.SELECT,
        bind: [notice_no], // or appropriate bindings
    })
```

### 5. **Potential Changes in Reserved Keywords**

#### Issue
With the upgrade to MySQL 8.0, some identifiers may now be reserved keywords. It's advisable to check if any column names or table names conflict with new reserved keywords.

#### Example
If `user` or `order` is used as a column name, it should be enclosed in backticks:
```sql
SELECT `user`, `order` FROM `table_name`
```

## Summary
To ensure compatibility with MySQL 8.0, the following actions should be taken:
- Update queries to use `?` for binding instead of named variables.
- Handle `LIMIT` and `OFFSET` correctly to avoid issues.
- Replace subqueries with `JOIN` where possible for better performance.
- Always use Sequelize's binding capabilities to prevent SQL injection.
- Check for any reserved keywords and enclose identifiers in backticks where necessary.

By implementing these changes, the application should function correctly with the upgraded MySQL database.