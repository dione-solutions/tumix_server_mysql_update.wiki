# SQL Migration Report for CargoSellBuyListController

## Overview

The migration from MySQL version 5.7 to 8.0 introduces several changes that may affect existing SQL queries. This report identifies potential failing queries within the provided TypeScript code, which uses Sequelize for database operations. Each identified issue includes a description of the problem and a suggested update to ensure compatibility with MySQL 8.0.

## Identified Issues and Solutions

### 1. SQL Mode Changes

**Problem:**
MySQL 8.0 has stricter SQL modes by default. This can lead to issues with queries that rely on implicit conversions or certain deprecated functions.

**Example of affected query:**
```sql
SELECT * FROM cargo WHERE cargoNo = ?
```

**Solution:**
Ensure that all comparisons are made with the correct data types. If `cargoNo` is of integer type, ensure that the value passed is also an integer. If the SQL mode is strict, you may need to explicitly convert types in your queries.

**Mocked Example:**
```ts
const cargoNo = parseInt(rj.cargoNo, 10); // Ensure cargoNo is an integer
var result = await CargoSellBuyListUtil.searchCargo(tran, officeNo, userNo, { cargoNo });
```

### 2. Removal of the `GROUP BY` Implicit Behavior

**Problem:**
In MySQL 8.0, the default behavior for `GROUP BY` has changed. Queries that do not specify all selected columns in the `GROUP BY` clause will raise an error.

**Example of affected query:**
```sql
SELECT officeNo, COUNT(*) FROM cargo GROUP BY officeNo
```

**Solution:**
Ensure that all non-aggregated columns in the `SELECT` clause are included in the `GROUP BY` clause.

**Mocked Example:**
```sql
SELECT officeNo, COUNT(*) FROM cargo GROUP BY officeNo, anotherColumn
```

### 3. Removal of `sql_mode` Options

**Problem:**
Certain `sql_mode` options that were previously available have been removed or changed in MySQL 8.0. For example, `NO_ZERO_DATE` and `NO_ZERO_IN_DATE` are now part of `STRICT_TRANS_TABLES`.

**Example of affected query:**
```sql
INSERT INTO cargo (dateField) VALUES ('0000-00-00')
```

**Solution:**
Avoid using zero dates in your application logic and ensure that valid dates are always inserted.

**Mocked Example:**
```ts
const dateField = rj.dateField || new Date().toISOString().slice(0, 10); // Use current date if not provided
await CargoSellBuyListUtil.insertCargo(tran, { dateField });
```

### 4. Deprecation of Certain Functions

**Problem:**
Some SQL functions may have been deprecated or changed in behavior. For example, functions like `PASSWORD()` and `ENCRYPT()` are no longer recommended for use.

**Example of affected query:**
```sql
SELECT PASSWORD('myPassword') AS hashedPassword
```

**Solution:**
Use more secure hashing methods such as `bcrypt` or `argon2` in your application logic instead of relying on SQL functions for password hashing.

**Mocked Example:**
```ts
import bcrypt from 'bcrypt';
const hashedPassword = await bcrypt.hash('myPassword', 10);
```

### 5. JSON Field Handling

**Problem:**
MySQL 8.0 has introduced improvements in handling JSON fields, but older methods may not function as expected.

**Example of affected query:**
```sql
SELECT JSON_EXTRACT(data, '$.key') FROM cargo
```

**Solution:**
Ensure that JSON fields are properly indexed and use the latest functions for JSON handling.

**Mocked Example:**
```sql
SELECT JSON_UNQUOTE(JSON_EXTRACT(data, '$.key')) FROM cargo;
```

## Conclusion

The transition from MySQL 5.7 to 8.0 necessitates careful attention to SQL queries and their behavior. This report outlines key areas that may require adjustments in the `CargoSellBuyListController` to ensure compatibility with the new MySQL version. Each identified issue includes a description, mock example, and suggested solution to facilitate a smooth transition. 

It is recommended to thoroughly test each change in a staging environment before deploying to production to ensure that all functionalities work as intended.