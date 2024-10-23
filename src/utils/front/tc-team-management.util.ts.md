# SQL Update Report for TypeScript Code

## Overview
This report identifies SQL queries in the provided TypeScript code that may be failing due to changes in the SQL database from version 5.7 to version 8.0. The new version has introduced stricter SQL syntax and behavior changes that could affect the execution of the existing queries. 

## Identified Issues

### 1. Use of `$` for Bind Parameters
#### Problem
In the `selectTeamUser` method, the code uses `$team_no` for bind parameters. This syntax is not valid in MySQL 8.0, which expects `?` placeholders for prepared statements.

#### Code Segment
```ts
let sql = `
  SELECT
    u.*
  FROM user AS u
  WHERE
    u.team_no = $team_no
    AND ( u.deletedAt > now() OR u.deletedAt IS NULL )
`
```

#### Suggested Fix
Replace `$team_no` with a `?` placeholder and adjust the binding accordingly.

#### Updated Code
```ts
let sql = `
  SELECT
    u.*
  FROM user AS u
  WHERE
    u.team_no = ?
    AND ( u.deletedAt > now() OR u.deletedAt IS NULL )
`
let bind = [TeamNo]; // Update bind to be an array
```

### 2. Handling of `deletedAt` Field
#### Problem
In MySQL 8.0, the behavior of `NULL` comparisons could be stricter, especially if the `deletedAt` column has a different data type or is indexed differently. The condition `u.deletedAt > now()` might not behave as expected if `deletedAt` is not properly indexed or if there are changes in the default null handling.

#### Code Segment
```ts
AND ( u.deletedAt > now() OR u.deletedAt IS NULL )
```

#### Suggested Fix
Ensure that the `deletedAt` column is properly indexed and consider using `COALESCE` to provide a default value for `deletedAt`.

#### Updated Code
```ts
AND ( COALESCE(u.deletedAt, '9999-12-31') > now() )
```

### 3. Use of `now()` Function
#### Problem
The `now()` function might produce different results in MySQL 8.0, especially if the time zone settings have changed. Ensure that the time zone is correctly set in the MySQL configuration.

#### Suggested Fix
Consider using `CURRENT_TIMESTAMP` instead of `now()` as it is more explicit and may yield better compatibility.

#### Updated Code
```ts
AND ( u.deletedAt > CURRENT_TIMESTAMP OR u.deletedAt IS NULL )
```

## Final Updated Code
Here’s how the `selectTeamUser` method should look after applying the fixes:

```ts
public static selectTeamUser( TeamNo: number, tran: Transaction ):Promise<User[]> {
  return new Promise((resolve, reject) => {
    let sql = `
      SELECT
        u.*
      FROM user AS u
      WHERE
        u.team_no = ?
        AND ( COALESCE(u.deletedAt, '9999-12-31') > CURRENT_TIMESTAMP )
    `
    let bind = [TeamNo];
    sequelize.query<User>(sql, {
      type: QueryTypes.SELECT,
      bind: bind,
      transaction: tran
    })
    .then(result => {
      resolve(result);
    })
    .catch(err => {
      console.trace('ApplicationErrorStackTrace');
      console.dir(err);
      reject(err);
    });
  });
}
```

## Conclusion
The above changes should address the identified issues with the SQL queries in the TypeScript code due to the upgrade from MySQL 5.7 to 8.0. It is recommended to thoroughly test the updated queries in a staging environment to ensure they work as expected before deploying to production.