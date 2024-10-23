# Report on SQL Query Failures due to MySQL Version Upgrade

## Overview
The transition from MySQL version 5.7 to 8.0 has introduced several changes in SQL behavior, particularly regarding reserved keywords, stricter SQL modes, and deprecated features. The following report identifies potential failure points in the provided TypeScript code and recommends updates to ensure compatibility with MySQL 8.0.

## Identified Issues and Recommendations

### 1. Reserved Keywords
**Problem:** MySQL 8.0 has introduced stricter checks for reserved keywords. If any of the table or column names used in the queries are reserved keywords, they need to be escaped using backticks.

**Example:**
If the column name `sort` or `user` is being used in queries, it may cause issues.

**Update:**
Use backticks to escape the column names.

**Before:**
```sql
SELECT sort FROM improvement_standards_mail_destination WHERE user_no = :userNo;
```

**After:**
```sql
SELECT `sort` FROM `improvement_standards_mail_destination` WHERE `user_no` = :userNo;
```

### 2. SQL Mode Changes
**Problem:** MySQL 8.0 has a default SQL mode that includes `STRICT_TRANS_TABLES` and `NO_ZERO_DATE`, which can lead to failures if null values or invalid dates are inserted into date fields.

**Example:**
Inserting or updating records without proper date validation.

**Update:**
Ensure that all date fields are correctly validated before insertion or updates.

**Before:**
```ts
const mlimitMom = moment();
mlimitMom.add(registMailLimitMinutes, 'minutes');
const insertValues = {
    ...
    mail_cersification_session_limit: mlimitMom.toDate()
}
```

**After:**
```ts
if (!mlimitMom.isValid()) {
    throw new ApplicationError("Invalid date for mail_cersification_session_limit");
}
```

### 3. Changes in Default Character Set
**Problem:** MySQL 8.0 defaults to `utf8mb4` for new databases. If the existing database was using a different character set, this could result in issues with data retrieval or insertion.

**Update:**
Ensure that the database connection and model definitions explicitly specify the character set.

**Before:**
```ts
const sequelize = new Sequelize('database', 'username', 'password');
```

**After:**
```ts
const sequelize = new Sequelize('database', 'username', 'password', {
    dialectOptions: {
        charset: 'utf8mb4'
    }
});
```

### 4. Deprecated Functions
**Problem:** Some functions might have been deprecated or removed in MySQL 8.0.

**Example:**
Using `GROUP_CONCAT()` without a proper `ORDER BY` clause might yield different results in 8.0.

**Update:**
Always use `ORDER BY` within `GROUP_CONCAT()`.

**Before:**
```sql
SELECT GROUP_CONCAT(user_name) FROM users;
```

**After:**
```sql
SELECT GROUP_CONCAT(user_name ORDER BY user_name) FROM users;
```

### 5. Error Handling Changes
**Problem:** The way errors are handled in MySQL 8.0 may differ, particularly with respect to the type of error thrown.

**Update:**
Ensure that error handling is robust and that it captures specific error codes.

**Before:**
```ts
catch (err) {
    console.trace('ApplicationErrorStackTrace');
    console.dir(err);
    reject(err);
}
```

**After:**
```ts
catch (err) {
    if (err.code === 'ER_DUP_ENTRY') {
        console.error('Duplicate entry detected');
    }
    console.trace('ApplicationErrorStackTrace');
    console.dir(err);
    reject(new ApplicationError(err.message));
}
```

## Conclusion
Each of the identified potential failures in the provided TypeScript code must be addressed to ensure successful operation under MySQL 8.0. By implementing the recommendations above, you can mitigate risks associated with the upgrade and maintain the integrity of the application.