# SQL Query Migration Report: SQL 5.7 to 8.0

This report outlines the SQL queries in the provided TypeScript code that may fail after migrating from MySQL version 5.7 to 8.0. The report identifies the problematic queries, provides examples of the issues, and suggests modifications to ensure compatibility with the new database version.

## 1. Use of Named Parameters in SQL Queries

### Problem:
In MySQL 8.0, named parameters (like `$mail_address`) may not be supported in the same way as in previous versions. This can lead to errors when executing queries.

### Example:
```sql
SELECT
    *
FROM
    user
WHERE
    mail_address = $mail_address
```

### Suggested Fix:
Replace named parameters with positional placeholders (`?`) and pass the parameters as an array in the `bind` option.

### Updated Query:
```ts
let sql = `
SELECT
    *
FROM
    user
WHERE
    mail_address = ?
`;
let bind = [mailAddress];
```

## 2. Use of `NOW()` in `SHA2` and `DATE_ADD`

### Problem:
The use of functions like `NOW()` inside `SHA2` and `DATE_ADD` may lead to unexpected behavior in MySQL 8.0 due to changes in how these functions are evaluated. 

### Example:
```sql
SHA2(concat($mail_address, NOW(), DATE_ADD(NOW(), INTERVAL $session_limit DAY)), 256)
```

### Suggested Fix:
Store the result of `NOW()` in a variable or use a subquery to ensure consistent results.

### Updated Query:
```ts
const now = new Date();
let sql = `
INSERT INTO 
  mailaddress_demand(
    mailaddress,
    mail_session,
    ...
  )
  VALUES(
    ?,
    SHA2(concat(?, ?, ?), 256),
    ...
  );
`;
let bind = [
  mailAddress,
  mailAddress,
  now,
  new Date(now.getTime() + sessionLimit * 24 * 60 * 60 * 1000) // Adjust for your session limit
];
```

## 3. Handling of `deletedAt` Fields

### Problem:
The handling of soft delete fields (like `deletedAt`) may need to be explicitly handled in MySQL 8.0 to avoid unexpected results. 

### Example:
```sql
WHERE
    user_no = $user_no
    AND
    deletedAt IS NULL;
```

### Suggested Fix:
Ensure that all queries consistently check for `deletedAt IS NULL` and consider using a common function or method to handle soft deletes.

### Updated Query:
```ts
let sql = `
SELECT
    *
FROM
    user
WHERE
    user_no = ?
    AND
    deletedAt IS NULL;
`;
let bind = [user_no];
```

## 4. `bulkCreate` and `update` with `sequelize.fn('NOW')`

### Problem:
Using `sequelize.fn('NOW')` in bulk operations may lead to issues with how timestamps are handled in MySQL 8.0.

### Example:
```ts
createdAt: sequelize.fn('NOW')
```

### Suggested Fix:
Use JavaScript's date object for consistency across all operations.

### Updated Query:
```ts
createdAt: new Date(),
updatedAt: new Date(),
```

## 5. Change in Default SQL Modes

### Problem:
MySQL 8.0 introduces stricter SQL modes by default, which might affect how queries are executed, especially those relying on implicit conversions.

### Suggested Fix:
Make sure to explicitly define any conversions in the queries.

### Example:
```sql
SELECT * FROM user WHERE user_no = $user_no
```

### Updated Query:
```ts
let sql = `
SELECT
    *
FROM
    user
WHERE
    CAST(user_no AS CHAR) = ?;
`;
let bind = [user_no.toString()];
```

## Conclusion

The migration from MySQL 5.7 to 8.0 may introduce issues related to named parameters, function evaluations, and stricter SQL modes. By following the suggested updates, you can ensure that the SQL queries in the provided TypeScript code function correctly in MySQL 8.0. 

It's recommended to thoroughly test each query after making these adjustments to confirm compatibility with the new database version.