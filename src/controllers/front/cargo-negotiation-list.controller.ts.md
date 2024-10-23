# SQL Query Update Report for Migration from MySQL 5.7 to 8.0

## Overview
The code provided is a TypeScript controller that interacts with a MySQL database using Sequelize ORM. After the upgrade from MySQL 5.7 to 8.0, certain queries may fail due to deprecated features or changes in SQL syntax. This report identifies potential issues in the SQL queries and provides solutions to ensure compatibility with MySQL 8.0.

## Identified Issues

### 1. **Usage of `isArray` from `util`**
#### Problem
The use of `isArray` for checking the result of database queries may not yield the expected results if the return type has changed in the new version.

#### Solution
Instead of using `isArray`, utilize `Array.isArray()` to verify if the result is an array.

#### Example Update
```ts
if (!Array.isArray(result) || result[0] !== 1) {
    throw new ApplicationError(ApplicationError.MSG_INVALID_DBDATA);
}
```

### 2. **Handling of Transactions**
#### Problem
MySQL 8.0 has improved its handling of transactions, including stricter checks on transaction states. If there are any issues with the transaction, it may lead to unexpected behaviors.

#### Solution
Ensure that the transaction is properly committed and rolled back in case of errors. Also, use `await` for the rollback to ensure that it completes before moving on.

#### Example Update
```ts
catch (e) {
    console.trace("ApplicationErrorStackTrace");
    console.dir(e);
    await tran.rollback(); // Ensure rollback is awaited
    throw e;
}
```

### 3. **Potentially Deprecated SQL Functions**
#### Problem
Certain SQL functions or operators may have been deprecated or modified in MySQL 8.0. For example, functions related to string comparisons or search may behave differently.

#### Solution
Review the SQL functions used in the utility methods (e.g., `CargoNegotiationListUtil.cargoNegotiationResultCheckOn`, `CargoNegotiationUtil.getCargoNegotiation`, etc.) and ensure they are updated according to MySQL 8.0 documentation. 

#### Example Update
If previously using a function like `IFNULL`, consider using `COALESCE` instead, which is more standard.

### 4. **Changes in Default Character Set**
#### Problem
MySQL 8.0 defaults to `utf8mb4` character set which may affect string comparisons and storage.

#### Solution
Ensure that your database tables are set to use `utf8mb4` if they were using the previous default character set. Also, review any queries that depend on specific character set behavior.

#### Example Update
Add a migration script to alter the character set:
```sql
ALTER TABLE your_table_name CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### 5. **Strict SQL Mode**
#### Problem
MySQL 8.0 has stricter SQL modes by default, which can cause queries that rely on implicit conversions or other leniencies to fail.

#### Solution
Review your queries and ensure they conform to the stricter SQL standards. Explicitly handle NULL values and data type conversions.

#### Example Update
Instead of performing implicit conversions, use explicit type casting:
```sql
SELECT CAST(column_name AS CHAR) FROM your_table_name;
```

## Conclusion
The migration from MySQL 5.7 to 8.0 may introduce several issues in SQL queries due to deprecated features, stricter rules, and changes in default settings. The above recommendations should help in updating the queries and ensuring compatibility. It's essential to thoroughly test each change to confirm that the application behaves as expected in the new environment.