# Report on SQL Query Failures After Database Upgrade from MySQL 5.7 to 8.0

## Overview

After upgrading the SQL database from version 5.7 to version 8.0, certain SQL queries and logic in the `tc-number-information.controller.ts` file are failing. This report identifies the segments of the code that are likely causing issues, explains the problems, and provides solutions to update the code for compatibility with the new database version.

## Identified Issues

### 1. Default SQL Modes

**Description of the Problem:**
MySQL 8.0 has introduced stricter SQL modes by default compared to 5.7. This can cause legacy queries that rely on non-standard behaviors (e.g., silent data truncation) to fail.

**Example of a Failing Query:**
If the `setShippingOrderInfo` method in `TcNumberInformationUtil` includes a query that relies on implicit type conversion or allows null values in a non-nullable context, this could trigger an error.

**Update Required:**
- Explicitly define the SQL modes for your connection. If your application relies on specific modes, you may need to modify the connection settings in your Sequelize configuration.
  
```ts
sequelize = new Sequelize(database, username, password, {
    dialect: 'mysql',
    dialectOptions: {
        // Example of setting SQL modes
        flags: '-FOUND_ROWS',
        // Other flags as needed
    },
    logging: console.log, // Optional: helps in debugging
});
```

### 2. Changes in JSON Handling

**Description of the Problem:**
MySQL 8.0 has improved support for JSON, but the handling of JSON data types in queries may differ. If any queries in the `setShippingOrderInfo` method are manipulating JSON data directly, they may fail under the new version.

**Example of a Failing Query:**
```sql
SELECT JSON_EXTRACT(data, '$.key') FROM my_table WHERE id = :id;
```
If the JSON structure does not match, or if the key does not exist, it could raise an error.

**Update Required:**
- Ensure that JSON keys exist before querying or handle errors gracefully.

```ts
let keyValue = JSON_EXTRACT(data, '$.key') || null; // Fallback to null if key doesn't exist
```

### 3. Deprecated Features

**Description of the Problem:**
Certain SQL features that were available in MySQL 5.7 may have been deprecated in 8.0. This includes certain implicit conversions or functions that are no longer supported.

**Example of a Failing Query:**
Using deprecated functions like `PASSWORD()` or `OLD_PASSWORD()` could lead to failures.

**Update Required:**
- Review and replace deprecated functions with their recommended alternatives. 

```sql
-- Old way
SELECT PASSWORD('my_password');

-- New way
SELECT SHA2('my_password', 256); // Example replacement
```

### 4. Transaction Management

**Description of the Problem:**
The transaction handling in Sequelize may behave differently under the new version, especially in how automatic rollbacks are managed.

**Example of a Failing Transaction:**
If the transaction is not being properly committed or rolled back due to an error in the promise chain, it could lead to inconsistencies.

**Update Required:**
- Ensure that transactions are correctly managed and that errors are caught appropriately.

```ts
return sequelize.transaction(async (tran: Transaction) => {
    // Your transaction logic here
}).then(() => {
    // Commit logic
}).catch((error) => {
    // Rollback logic
    console.error('Transaction failed:', error);
});
```

## Conclusion

The upgrade from MySQL 5.7 to 8.0 can introduce several issues due to stricter SQL modes, changes in JSON handling, deprecated features, and transaction management differences. It is crucial to review and test all SQL queries and logic in the `tc-number-information.controller.ts` file to ensure compatibility with the new database version. The examples and updates provided should guide the necessary changes to resolve these issues.