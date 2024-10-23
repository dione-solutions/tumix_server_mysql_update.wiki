# SQL Migration Report: Issues Identified After Upgrading from MySQL 5.7 to 8.0

## Overview

After upgrading the SQL database from version 5.7 to 8.0, several queries in the TypeScript code have started failing. This report identifies the problematic segments of code, explains the issues, and provides recommendations for resolving them.

---

## 1. Problematic SQL Query in `getData`

### Original Code
```ts
const sql = `
SELECT
    au.alternate_user_no,
    au.classification,
    u.user_no,
    u.mail_address AS id
FROM alternate_user AS au
JOIN user AS u ON u.user_no = au.alternate_user_no AND u.deletedAt IS NULL
WHERE
    au.user_no = $user_no
`;
```

### Issue
In MySQL 8.0, the use of positional parameters (like `$user_no`) in raw SQL queries is not supported. Instead, named parameters should be used.

### Update Required
Change `$user_no` to `:user_no` to use named binding.

### Updated Code
```ts
const sql = `
SELECT
    au.alternate_user_no,
    au.classification,
    u.user_no,
    u.mail_address AS id
FROM alternate_user AS au
JOIN user AS u ON u.user_no = au.alternate_user_no AND u.deletedAt IS NULL
WHERE
    au.user_no = :user_no
`;
```

---

## 2. SQL Parameter Binding

### Original Code
```ts
sequelize.query(sql, {
    type: QueryTypes.SELECT,
    bind: {
        user_no: user_no
    }
})
```

### Issue
As mentioned earlier, `$user_no` needs to be replaced with `:user_no` for the binding to work correctly with MySQL 8.0.

### Updated Code
```ts
sequelize.query(sql, {
    type: QueryTypes.SELECT,
    bind: {
        user_no: user_no
    }
})
```
No changes are needed here, as the binding object remains the same.

---

## 3. Error Handling in Promises

### Original Code
```ts
.catch(err => {
    console.trace('ApplicationErrorStackTrace');
    console.dir(err);
    reject(err);
});
```

### Issue
While not directly related to SQL syntax, error handling might need to be reviewed to ensure that the error messages are clear and informative. With the upgrade, more detailed error messages could be available, and it’s important to log them appropriately.

### Recommendation
Consider logging the full error stack and any relevant information to aid in debugging.

### Updated Code
```ts
.catch(err => {
    console.trace('ApplicationErrorStackTrace');
    console.dir(err);
    console.error('Detailed Error:', err.stack || err.message);
    reject(err);
});
```

---

## 4. Use of `async/await` in `deleteAlternateUser`, `deleteUserAuthority`, and `deleteUser`

### Original Code
```ts
await AlternateUser.destroy({
    where: {
        alternate_user_no: alternate_user_no
    },
    transaction: tran
}).catch(err => {
    console.trace("ApplicationErrorStackTrace");
    console.dir(err);
    throw new Error(err.message);
});
```

### Issue
No direct SQL issues were found here, but ensure that all asynchronous operations are properly awaited to avoid unhandled promise rejections.

### Recommendation
Consider using `try/catch` blocks for better error handling.

### Updated Code
```ts
try {
    await AlternateUser.destroy({
        where: {
            alternate_user_no: alternate_user_no
        },
        transaction: tran
    });
} catch (err) {
    console.trace("ApplicationErrorStackTrace");
    console.dir(err);
    throw new Error(err.message);
}
```

---

## Conclusion

The migration from MySQL 5.7 to 8.0 requires specific changes to SQL queries, particularly in how parameters are bound. Ensuring that code is updated to use named parameters and refining error handling will help maintain robust functionality moving forward. 

Make sure to test all changes thoroughly in a development environment before deploying to production to ensure compatibility with the new database version.