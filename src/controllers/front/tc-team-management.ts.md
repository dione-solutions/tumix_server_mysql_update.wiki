# SQL Queries Update Report for Migration from MySQL 5.7 to 8.0

This report identifies the segments of TypeScript code that may be failing due to the update from MySQL 5.7 to 8.0. Each identified query will include a description of the problem, a mocked example, and an explanation of how to update the query to ensure compatibility with the new database version.

## Overview of Changes in MySQL 8.0

MySQL 8.0 introduced several changes that could affect existing SQL queries, including:

- Changes in default SQL modes.
- Changes to the handling of NULL values.
- Changes in the behavior of certain functions and operators.
- Introduction of stricter data validation.

## Identified Issues

### 1. Handling of NULL Values

#### Problem
In the `deleteTeam` method, the check for NULL values in `TeamNo` is done using:
```ts
if ( TeamNo == null || TeamNo === undefined ) {
```
In MySQL 8.0, the handling of NULL values may be stricter, and comparisons may yield unexpected results if the SQL mode includes `STRICT_TRANS_TABLES`.

#### Mocked Example
Assume `rj.team_no` is undefined or null:
```json
{
  "team_no": null
}
```

#### Update Required
Ensure that the SQL mode is compatible and that you handle NULL checks explicitly. Instead of relying on the current check, consider using:
```ts
if ( !TeamNo ) {
```

### 2. Data Deletion and Affected Rows

#### Problem
The code checks if the rows affected by a delete operation match the expected value (1). However, if the deletion fails silently or if multiple rows are deleted, it could lead to an unexpected error:
```ts
if ( tdata !== 1 ) {
  throw new ApplicationError(ApplicationError.MSG_INVALID_DBDATA)
}
```
In MySQL 8.0, the behavior of `DELETE` statements may be affected by the introduction of new SQL modes.

#### Mocked Example
If the delete statement affects multiple rows:
```sql
DELETE FROM teams WHERE team_no = 'team123';
-- Affects 2 rows instead of 1
```

#### Update Required
To ensure that the deletion works as intended, consider using:
```ts
if ( tdata !== 1 ) {
  // Log the number of affected rows for debugging
  console.error(`Expected 1 row to be deleted, but got ${tdata}`);
  throw new ApplicationError(ApplicationError.MSG_INVALID_DBDATA);
}
```

### 3. User Update Check

#### Problem
Similar to the deletion check, updating user information checks for affected rows:
```ts
if ( rdata[0] > 1 ) {
  throw new ApplicationError(ApplicationError.MSG_INVALID_DBDATA)
}
```
This could lead to issues if the update affects multiple rows, which may now be more strict under MySQL 8.0.

#### Mocked Example
If the update affects multiple users:
```sql
UPDATE users SET team_no = NULL WHERE user_no = 'user123';
-- Affects more than one user
```

#### Update Required
Modify the check to ensure that it aligns with expected outcomes:
```ts
if ( rdata[0] !== 1 ) {
  console.error(`Expected 1 user to be updated, but got ${rdata[0]}`);
  throw new ApplicationError(ApplicationError.MSG_INVALID_DBDATA);
}
```

## Conclusion

The transition from MySQL 5.7 to 8.0 requires careful consideration of how SQL queries handle NULL values, data deletion, and updates. The identified segments of code may need adjustments to ensure compatibility with the new database version. By implementing the suggested updates, the application should function correctly with MySQL 8.0.