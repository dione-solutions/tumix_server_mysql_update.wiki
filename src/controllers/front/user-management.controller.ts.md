# SQL Query Update Report for Migration from MySQL 5.7 to 8.0

## Overview

This report identifies SQL queries in the provided TypeScript code that are likely to fail due to changes introduced in MySQL 8.0. Each section outlines the problem, provides an example of the failing query, and suggests how to update it to comply with the new database version.

### 1. Use of `lock` in Transactions

**Problem:**
In MySQL 8.0, the behavior of row-level locking has been refined, and the use of the `LOCK` keyword in transactions may lead to unexpected behavior if not handled correctly. If the locking mechanism is not required or misused, it can cause deadlocks or performance issues.

**Example Query:**
```ts
const resendUser = await User.findByPk(
    userItem.user_no,
    {
        transaction: tran,
        lock: Transaction.LOCK.UPDATE,
    }
);
```

**Suggested Update:**
Ensure that the locking mechanism is necessary. If not, remove the `lock` option entirely. If locking is required, consider using `SELECT FOR UPDATE` explicitly in your queries.

```ts
const resendUser = await User.findByPk(userItem.user_no, { transaction: tran });
// Consider using explicit locking if necessary.
```

### 2. Usage of `paranoid` and `raw` Attributes

**Problem:**
MySQL 8.0 introduces stricter handling of soft deletes. The `paranoid` attribute in Sequelize may not be sufficient if the underlying table structure is not properly set up. 

**Example Query:**
```ts
const res = await CustomUserClassification.findAll(
    {
        where: {
            office_no: user.office_no
        },
        paranoid: true,
        raw: true,
        transaction: null,
    }
);
```

**Suggested Update:**
Ensure that the `deletedAt` column exists and is properly configured for soft deletion. If necessary, switch to a standard query without the `paranoid` attribute.

```ts
const res = await CustomUserClassification.findAll(
    {
        where: {
            office_no: user.office_no
        },
        raw: true, // Ensure this is necessary
        transaction: null,
    }
);
```

### 3. Handling of JSON Data Types

**Problem:**
MySQL 8.0 has improved support for JSON data types. If any of the queries involve JSON columns, ensure that the syntax and functions used are compatible with the new version.

**Example Query:**
```ts
const result = await UserManagementUtil.getOrganizationName(referableOrg, new Date(), user, tran);
```

**Suggested Update:**
If `referableOrg` contains JSON data, ensure that you are using compatible JSON functions. You may need to adjust the way you access or manipulate JSON data.

```ts
const results = referableOrg.map(org => JSON.parse(org.data)); // Example if `data` is JSON
```

### 4. Password Hashing and Security Enhancements

**Problem:**
MySQL 8.0 has introduced new security features and algorithms for password storage. Ensure that any password-related queries or updates comply with the new security standards.

**Example Query:**
```ts
const result = await UserManagementUtil.updateUserPassword(user.user_no, rj.userItem.passwd, tran);
```

**Suggested Update:**
Consider using a more secure hashing algorithm if the current implementation uses outdated methods. Ensure that any passwords stored in the database are hashed using a strong algorithm.

```ts
const hashedPassword = bcrypt.hashSync(rj.userItem.passwd, 10); // Use bcrypt or similar
await UserManagementUtil.updateUserPassword(user.user_no, hashedPassword, tran);
```

### 5. Handling of `date` and `datetime` Types

**Problem:**
MySQL 8.0 has introduced stricter handling of `date` and `datetime` types. Any operations involving these types should be verified to ensure compatibility.

**Example Query:**
```ts
mlimitMom.add(registMailLimitMinutes, 'minutes');
```

**Suggested Update:**
Ensure that any date manipulation functions are compatible with MySQL 8.0. If you're using Sequelize, ensure that you're passing proper Date objects.

```ts
const mlimitMom = moment().add(registMailLimitMinutes, 'minutes').toDate();
```

## Conclusion

The migration from MySQL 5.7 to 8.0 requires careful attention to the queries and their usage of SQL features. The above sections highlight areas that may need adjustments. Thorough testing is recommended to ensure that all functionalities work as expected in the new environment.