# SQL Update Compatibility Report

## Overview

After upgrading the SQL database from version 5.7 to version 8.0, several SQL queries in the TypeScript code have started failing. This report identifies the problematic segments, explains the issues, and provides updated examples to ensure compatibility with the new database version.

## Failing Queries and Solutions

### 1. **Handling of JSON Data Types**

#### Problem
In MySQL 8.0, there are stricter requirements for JSON data handling. Queries that involve JSON fields may fail if they do not conform to the expected syntax or if they rely on deprecated functions.

#### Example
Assuming `UserManagementUtil.getUserFromMailSession(sess, tran)` retrieves data that includes a JSON field, if the JSON data is improperly formatted or accessed, it may cause errors.

#### Solution
Ensure that JSON fields are properly formatted and accessed using the appropriate JSON functions. For instance, if accessing a JSON object, use `JSON_EXTRACT` instead of direct object access.

```sql
-- Old way (may fail)
SELECT * FROM users WHERE user_data->>'$.email' = 'test@example.com';

-- New way
SELECT * FROM users WHERE JSON_EXTRACT(user_data, '$.email') = 'test@example.com';
```

### 2. **Deprecation of Certain SQL Modes**

#### Problem
Some SQL modes that were available in MySQL 5.7 may be deprecated or removed in MySQL 8.0. If the application relies on these modes, it may lead to errors.

#### Example
If strict mode was being utilized and the application did not handle NULL values correctly, it might result in errors.

#### Solution
Modify the application logic to handle NULL values and ensure that all necessary fields have valid defaults or are properly managed.

```ts
// Before
const userSession = userItem.user_session;

// After - Ensure no null values
const userSession = userItem.user_session || 'default_session';
```

### 3. **User Management Utility Functions**

#### Problem
The utility functions such as `UserManagementUtil.getUserFromMailSession` and `UserApplyUtil.userMailAdressExistOtherMe` may rely on SQL queries that are no longer compatible with MySQL 8.0.

#### Example
If these functions contain queries that use deprecated or changed syntax, they will fail.

#### Solution
Review and update the SQL queries within these utility functions to ensure they comply with MySQL 8.0 standards.

```ts
// Example of a possible change in UserManagementUtil
public static async getUserFromMailSession(sess: string, tran: Transaction, checkUnique: boolean = false): Promise<any[]> {
    const query = `
        SELECT * FROM users WHERE mail_session = :sess
        ${checkUnique ? 'LIMIT 1' : ''}
    `;
    return await sequelize.query(query, {
        replacements: { sess },
        transaction: tran,
        type: QueryTypes.SELECT
    });
}
```

### 4. **Password Hashing**

#### Problem
If the hashing method for passwords is not compatible with the current security standards in MySQL 8.0, it may lead to security vulnerabilities or failed logins.

#### Example
If using SHA256 hashing directly in SQL queries, issues may arise due to changes in encryption standards.

#### Solution
Ensure that password hashing is done in the application layer rather than directly in SQL. Use a secure library to hash passwords.

```ts
// Before - direct SQL hashing (may fail)
const hashedPassword = SHA256(userItem.passwd);

// After - application layer hashing
const hashedPassword = await bcrypt.hash(userItem.passwd, 10);
```

### 5. **Transaction Management**

#### Problem
Changes in transaction handling or isolation levels may lead to unexpected behaviors during concurrent transactions.

#### Example
If transactions are not properly managed or if the isolation levels are not compatible, it may cause deadlocks or data inconsistencies.

#### Solution
Ensure that all transactions are properly committed or rolled back and that the isolation levels are set correctly.

```ts
return sequelize.transaction(async (tran: Transaction) => {
    // Ensure proper handling of transactions
    await someDatabaseOperation({ transaction: tran });
}).catch(err => {
    // Handle errors appropriately
    await tran.rollback();
});
```

## Conclusion

The upgrade from MySQL 5.7 to 8.0 introduces several changes that can affect the SQL queries in the provided TypeScript code. The above examples highlight common issues and provide solutions for ensuring compatibility. It is crucial to thoroughly test all queries and transaction logic after making these adjustments to confirm they function correctly in the new environment.