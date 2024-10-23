# SQL Query Update Report for Migration from MySQL 5.7 to 8.0

## Overview
The migration from MySQL version 5.7 to 8.0 introduces several changes that may affect existing SQL queries. Below are the identified queries in the provided TypeScript code that are likely to fail due to changes in SQL syntax, reserved keywords, and other adjustments in MySQL 8.0.

## Identified Issues and Solutions

### 1. **Issue with Parameter Binding Syntax**
#### Query:
```sql
WHERE t.trouble_no = $trouble_no
```
#### Problem:
In MySQL 8.0, the use of `$` for parameter binding is not supported. Instead, you should use `:` for named parameters.

#### Solution:
Update the parameter binding syntax as follows:
```sql
WHERE t.trouble_no = :trouble_no
```
#### Mocked Example:
```ts
let query = `
SELECT ...
WHERE t.trouble_no = :trouble_no
`;
let bind = { trouble_no: trouble_no };
```

### 2. **Issue with the `UPDATE` Statement Parameter Binding**
#### Query:
```sql
SET
user_comment = $troubleComment,
comment_user_no = $comment_user_no,
comment_updatedAt = now()
```
#### Problem:
Similar to the first issue, the `$` syntax for binding parameters is not valid in MySQL 8.0.

#### Solution:
Change the parameter binding to use `:` instead of `$`:
```sql
SET
user_comment = :troubleComment,
comment_user_no = :comment_user_no,
comment_updatedAt = now()
```
#### Mocked Example:
```ts
let sql = ` 
UPDATE trouble 
SET
user_comment = :troubleComment,
comment_user_no = :comment_user_no,
comment_updatedAt = now()
WHERE
trouble_no = :troubleNo` ;
```
### 3. **Use of `LIMIT` with Offset**
#### Query:
```sql
LIMIT :offset, :limit
```
#### Problem:
While the syntax is still correct in MySQL 8.0, it is important to ensure the correct order of parameters. The offset should come before the limit, but it is also crucial to ensure that the parameters are correctly replaced.

#### Solution:
Ensure that the parameters are correctly bound in the query execution:
```ts
LIMIT :limit OFFSET :offset
```
#### Mocked Example:
```ts
let query = `
SELECT ...
LIMIT :limit OFFSET :offset
`;
let bind = { limit: limit, offset: offset };
```

### 4. **Changes in Reserved Keywords**
#### Problem:
Certain keywords may have changed or become reserved in MySQL 8.0. For example, `COMMENT` might be treated as a reserved keyword.

#### Solution:
If you are using any reserved keywords as column names, you should wrap them in backticks. For instance:
```sql
SELECT `COMMENT`, ...
```
#### Mocked Example:
```ts
let query = `
SELECT
t.trouble_no,
trouble_date,
load_type,
transit_flag,
truble_status,
`COMMENT`,
...
`;
```

## Conclusion
The provided code contains several SQL queries that need to be updated to be compatible with MySQL 8.0. The main issues involve the parameter binding syntax, the correct usage of `LIMIT`, and potential reserved keyword conflicts. By making the suggested changes, the queries should function correctly in the new database version. 

Please ensure to test all queries after making these updates to confirm that they return the expected results.