# SQL Query Compatibility Report for MySQL 8.0 Update

The following report details the failing SQL queries in the TypeScript code provided after the upgrade from MySQL 5.7 to 8.0. Each section includes a description of the issue, a mocked example, and the recommended changes.

## 1. Parameter Binding Syntax

### Problem:
In MySQL 8.0, the `$` prefix for parameter binding in raw SQL queries is no longer supported. Instead, the `?` placeholder should be used for parameterized queries.

### Affected Queries:
The following queries are affected:
- `updateUserSession`
- `getUserSession`
- `userMailAdressExist`
- `userMailAdressExistInTumix`

### Example of a Failing Query:
```sql
UPDATE
  user
SET
  user_session = SHA2(concat(mail_address, NOW(), DATE_ADD(NOW(), INTERVAL $session_limit_kind SECOND)), 256),
  ...
WHERE
  mail_address = $mailaddress
  AND
  user_no = $userno
  AND
  deletedAt IS NULL;
```

### Recommended Update:
Change the SQL queries to use `?` placeholders and pass the bind parameters as an array.

#### Updated Query:
```ts
let sql = `
  UPDATE
    user
  SET
    user_session = SHA2(concat(mail_address, NOW(), DATE_ADD(NOW(), INTERVAL ? SECOND)), 256),
    ...
  WHERE
    mail_address = ?
    AND
    user_no = ?
    AND
    deletedAt IS NULL;
`
let bind = [
  defines.PASSWORD_RESET_SESSION_LIMIT,
  mailInfo.mail_address,
  mailInfo.user_no
];
```

---

## 2. SHA2 Function Syntax

### Problem:
The function call syntax for `SHA2` remains the same, but ensure that the parameters are correctly passed as per the updated binding method.

### Example of a Failing Query:
```sql
passwd: sequelize.fn('SHA2', [userInfo.password, 256]),
```

### Recommended Update:
No change is necessary for this specific function. However, ensure that any `sequelize.fn` usage is correctly implemented with the new parameter binding.

---

## 3. Dealing with Reserved Words

### Problem:
In MySQL 8.0, some previously non-reserved words may now be reserved. Especially, the use of `user` as a table name could lead to ambiguity. It is advisable to use backticks around reserved words.

### Affected Queries:
All queries referencing the `user` table.

### Example of a Failing Query:
```sql
SELECT
    *
FROM
  user
WHERE
  mail_address = ? 
  AND deletedAt IS NULL;
```

### Recommended Update:
Wrap the table name in backticks to avoid ambiguity.

#### Updated Query:
```sql
SELECT
    *
FROM
  `user`
WHERE
  mail_address = ? 
  AND deletedAt IS NULL;
```

---

## Summary of Changes
1. **Parameter Binding**: Change `$` placeholders to `?` in SQL queries and use an array for binding.
2. **Reserved Words**: Use backticks for table names that may be reserved, such as `user`.

### Next Steps
- Implement the changes in the codebase.
- Test each modified query to ensure compatibility with MySQL 8.0.
- Monitor for any additional issues that may arise post-upgrade. 

By addressing these changes, the application should work seamlessly with MySQL 8.0.