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

#### Proposed Update
Utilize the `?` placeholder for binding parameters instead of `$variable_name`, which is the syntax for PostgreSQL or other databases.

#### Updated Code
```typescript
let sql = `SELECT nt.notice_no FROM notice as nt
WHERE nt.notice_no = ?
AND nt.deletedAt IS NULL`;
```

### 2. **Use of LIMIT with Offset**

#### Issue
The use of `LIMIT` with an offset in the `selectNotice` method is valid, but it's better to use the `OFFSET` keyword explicitly for clarity and to avoid potential issues.

#### Current Code
```typescript
if (limit){
    if(offset){
        limit_cond = ` LIMIT ${offset}, ${limit}`
    } else {
        limit_cond = ` LIMIT ${limit}`
    }
}
```

#### Proposed Update
Refactor the `LIMIT` clause to use `LIMIT` and `OFFSET` explicitly to enhance readability.

#### Updated Code
```typescript
if (limit) {
    limit_cond = ` LIMIT ${limit} OFFSET ${offset || 0}`;
}
```

### 3. **Raw SQL Queries in `getManagementFileInfo`**

#### Issue
The query in the `getManagementFileInfo` method does not utilize parameter binding, leaving it vulnerable to SQL injection and not following best practices.

#### Current Code
```typescript
const sql = `SELECT * FROM management_file
WHERE management_file_no = ${management_file_no}`;
```

#### Proposed Update
Use parameter binding with the `?` placeholder instead of directly injecting the variable into the SQL string.

#### Updated Code
```typescript
const sql = `SELECT * FROM management_file
WHERE management_file_no = ?`;
```

### 4. **Use of `COUNT` Subquery**

#### Issue
The subquery in the `selectNotice` method that counts management files may not fail but could be optimized for performance. MySQL 8.0 has introduced enhancements to subquery optimization that should be employed.

#### Current Code
```typescript
(SELECT COUNT(mf.management_file_no) FROM management_file as mf WHERE mf.notice_no= nt.notice_no AND mf.deletedAt IS NULL) as count_img
```

#### Proposed Update
Consider using a `JOIN` operation or a `LEFT JOIN` with `GROUP BY` to calculate the count concurrently with the main query.

#### Updated Code
```typescript
SELECT nt.notice_no, nt.title, nt.message, ...
FROM notice as nt
LEFT JOIN (
  SELECT notice_no, COUNT(*) as count_img 
  FROM management_file 
  WHERE deletedAt IS NULL 
  GROUP BY notice_no
) AS mf ON mf.notice_no = nt.notice_no
WHERE YEAR(nt.open_datetime) = ? AND nt.deletedAt IS NULL
ORDER BY nt.createdAt DESC
LIMIT ? OFFSET ?;
```

### Conclusion
The migration from MySQL 5.7 to 8.0 requires updating SQL queries to enhance compatibility, security, and performance. The updates provided in this report should ensure that the application continues to function correctly with the new database version. It is recommended to thoroughly test each updated segment to verify that it behaves as expected.