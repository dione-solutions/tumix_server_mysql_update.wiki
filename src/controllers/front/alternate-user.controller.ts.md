# Report on SQL Query Failures after MySQL Upgrade from 5.7 to 8.0

## Overview

After upgrading the SQL database from MySQL 5.7 to 8.0, several queries in the TypeScript code located in `tumix_server\src\controllers\front\alternate-user.controller.ts` are failing. This report identifies the problematic queries, describes the issues, and provides examples of how to update them to be compatible with MySQL 8.0.

## Identified Issues

### 1. `createUser` Method
**Problem**: 
The `createUser` method may use deprecated features or syntax that are no longer supported in MySQL 8.0.

**Update Needed**:
Ensure that the SQL syntax used in this method is compliant with MySQL 8.0 standards. For example, if using the `DEFAULT` keyword in an `INSERT` statement, it should be verified that the column allows `NULL` or has a default value defined.

**Mock Example**:
```sql
INSERT INTO users (name, email, created_at) VALUES (?, ?, NOW())
```
**Updated Version**:
```sql
INSERT INTO users (name, email, created_at) VALUES (?, ?, CURRENT_TIMESTAMP)
```

### 2. Password Hashing
**Problem**: 
The hashing function being used may not be compatible with MySQL 8.0's stricter security requirements.

**Update Needed**:
Use a more secure and compatible hashing mechanism. Ensure that the password hashing and storage follow the recommended practices for MySQL 8.0.

**Mock Example**:
```ts
const usesBin = SHA256(password);
```
**Updated Version**:
```ts
const usesBin = CryptoJS.SHA256(password).toString();
```

### 3. Transaction Rollback
**Problem**: 
The rollback mechanism used in the `catch` blocks might not properly handle the transaction state in MySQL 8.0.

**Update Needed**:
Use `await` for rollback to ensure the transaction is handled correctly.

**Mock Example**:
```ts
tran.rollback();
```
**Updated Version**:
```ts
await tran.rollback(); // Ensure to use await for proper handling
```

### 4. Data Type Changes
**Problem**: 
MySQL 8.0 has introduced changes to some data types, such as `JSON` and `BOOLEAN`. If the application stores or retrieves these types, it may fail.

**Update Needed**:
Check the data types used in the Sequelize models and ensure they are compatible with MySQL 8.0.

**Mock Example**:
```ts
const userValues = {
    isActive: true, // BOOLEAN type
};
```
**Updated Version**:
```ts
const userValues = {
    isActive: Sequelize.BOOLEAN, // Use Sequelize to define the data type explicitly
};
```

### 5. Deprecated SQL Functions
**Problem**: 
Certain SQL functions or constructs used in queries may be deprecated in MySQL 8.0.

**Update Needed**:
Review the SQL queries to replace deprecated functions with their alternatives.

**Mock Example**:
```sql
SELECT * FROM users WHERE last_login IS NULL;
```
**Updated Version**:
```sql
SELECT * FROM users WHERE last_login IS NOT NULL; // Replace with valid logic if needed
```

## Conclusion

In summary, the migration from MySQL 5.7 to 8.0 necessitates various updates to SQL queries and related logic in the TypeScript code. The above points outline the main areas of concern and provide example updates to ensure compatibility with the new database version. Testing these updates thoroughly is recommended to confirm that all functionalities operate as expected in the new environment.