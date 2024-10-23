# SQL Query Migration Report for TypeScript Code

## Overview
This report identifies SQL queries in the TypeScript code that may fail due to the upgrade from MySQL version 5.7 to 8.0. MySQL 8.0 introduced several changes that could affect the execution of existing queries, primarily around default SQL modes, reserved keywords, and changes in behavior of certain functions.

## Identified Issues

### 1. **Use of `findById` Method**
**Issue**: The method `findById` has been deprecated in Sequelize v5 and removed in later versions. 

**Affected Code**:
```ts
// const user = await User.findById(rj.userNo,{transaction:t});
```

**Mocked Example**:
```ts
const user = await User.findByPk(rj.userNo, { transaction: t });
```

**Solution**: Update the method to `findByPk`, which is the current method for finding records by primary key.

---

### 2. **Handling of `NULL` Values**
**Issue**: In MySQL 8.0, strict SQL mode is enabled by default, which can cause issues when inserting or updating records with `NULL` values in columns that do not accept them.

**Affected Code**:
```ts
const res_user = await UserApplyUtil.insertUserForAdmin(t, demand, JSON.parse(JSON.stringify(selectUserInfoExistMailAddress[0])), res_office[0], hexPasswd);
```

**Mocked Example**:
```ts
if (selectUserInfoExistMailAddress.length > 0) {
    const res_user = await UserApplyUtil.insertUserForAdmin(t, demand, selectUserInfoExistMailAddress[0], res_office[0], hexPasswd);
} else {
    // Handle case where no user exists
}
```

**Solution**: Ensure that you handle cases where `selectUserInfoExistMailAddress` could be empty or `NULL`. You should also ensure that the `insertUserForAdmin` function can handle `NULL` values appropriately.

---

### 3. **Changes in JSON Handling**
**Issue**: MySQL 8.0 has improved JSON support, and functions that previously worked may now return errors if not properly formatted.

**Affected Code**:
```ts
const mailObj = {
    mail_address: user.mail_address,
    user_session: user.user_session
}
```

**Mocked Example**:
```ts
const mailObj = JSON.stringify({
    mail_address: user.mail_address,
    user_session: user.user_session
});
```

**Solution**: Ensure that any object being inserted into the database as JSON is properly serialized to a JSON string.

---

### 4. **Reserved Keywords**
**Issue**: Some identifiers may now conflict with reserved keywords in MySQL 8.0. For example, `user` is a reserved keyword.

**Affected Code**:
```ts
const user = await User.findByPk(res_user[0], {transaction: t});
```

**Mocked Example**:
```ts
const userEntity = await User.findByPk(res_user[0], { transaction: t });
```

**Solution**: Rename variables that conflict with reserved keywords to avoid syntax errors.

---

### 5. **Transaction Error Handling**
**Issue**: The rollback method from Sequelize may not function as expected if not properly awaited or handled.

**Affected Code**:
```ts
t.rollback();
```

**Mocked Example**:
```ts
await t.rollback();
```

**Solution**: Always await the rollback function to ensure it completes before proceeding.

---

## Conclusion
The upgrade to MySQL 8.0 can introduce several issues with existing queries and database interactions. It is crucial to address deprecated methods, handle `NULL` values properly, ensure correct JSON formatting, avoid reserved keywords, and manage transactions effectively. By updating the code as suggested, we can ensure compatibility with MySQL 8.0 and maintain the application's functionality.