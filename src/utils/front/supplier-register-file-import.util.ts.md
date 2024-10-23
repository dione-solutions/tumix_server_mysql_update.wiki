# SQL Query Update Report for Migration from MySQL 5.7 to 8.0

This report identifies the SQL queries in the provided TypeScript code that are failing due to the migration from MySQL 5.7 to 8.0. Each failing query will be described along with the necessary changes to make it compatible with the new MySQL version.

## 1. Failing Queries

### 1.1. Use of `$` for Named Parameters

#### Problem
The queries in the code utilize `$` for named parameters (e.g., `$userNo`). In MySQL 8.0, this syntax may not be properly recognized depending on the SQL dialect or the configuration.

#### Example
```sql
AND bf.created_user_no = $userNo
```

#### Solution
Change the syntax to use `?` for positional parameters or ensure that the `$` syntax is correctly configured in your Sequelize settings.

#### Updated Query
```sql
AND bf.created_user_no = ?
```

#### Binding
```javascript
bind: [userNo]
```

### 1.2. Use of `now()`

#### Problem
In MySQL 8.0, the function `now()` is still valid, but it is advisable to use `CURRENT_TIMESTAMP` for better compatibility and clarity.

#### Example
```sql
AND (u.deletedAt > now() OR u.deletedAt IS NULL)
```

#### Solution
Replace `now()` with `CURRENT_TIMESTAMP`.

#### Updated Query
```sql
AND (u.deletedAt > CURRENT_TIMESTAMP OR u.deletedAt IS NULL)
```

### 1.3. Handling of JSON Data Types

#### Problem
If the application interacts with JSON data, MySQL 8.0 has stricter validation and may require explicit casting and handling of JSON data types.

#### Example
If any queries involve JSON fields, ensure they are properly handled.

#### Solution
Explicitly cast JSON fields when querying or inserting data.

#### Updated Query Example
```sql
WHERE JSON_UNQUOTE(json_column) = ?
```
Ensure that you handle JSON data types correctly throughout your application.

### 1.4. Use of `LIMIT` with `OFFSET`

#### Problem
The use of `LIMIT` with `OFFSET` is valid in MySQL 8.0, but ensure you're using proper syntax and that your application logic aligns with this.

#### Example
```sql
LIMIT ${offset}, ${limit}
```

#### Solution
Change to the following format for clarity:
```sql
LIMIT ? OFFSET ?
```

#### Updated Query
```sql
LIMIT ? OFFSET ?
```

#### Binding
```javascript
bind: [limit, offset]
```

### 1.5. Deprecated `JOIN` Syntax

#### Problem
Ensure that you are using the latest JOIN syntax. While your current usage may not be deprecated, it's good to verify that it conforms to best practices.

#### Example
```sql
LEFT JOIN user as u ON u.user_no = bf.created_user_no
```

#### Solution
No changes are required if the syntax is correct, but ensure that all JOINs are using proper aliases and conditions.

#### Updated Query
```sql
LEFT JOIN user u ON u.user_no = bf.created_user_no
```

## 2. Summary of Changes

To summarize, the following changes are recommended:

- Change named parameters from `$` to `?`.
- Replace `now()` with `CURRENT_TIMESTAMP`.
- Ensure proper handling of JSON data types.
- Use `LIMIT ? OFFSET ?` for pagination.
- Confirm all JOIN statements are using proper syntax.

## Conclusion

After implementing these changes, the SQL queries in your TypeScript code should work correctly with MySQL 8.0. Make sure to test the application thoroughly to catch any further compatibility issues.