# Report on SQL Query Failures After Database Upgrade from MySQL 5.7 to 8.0

## Overview
After upgrading from MySQL version 5.7 to 8.0, certain SQL queries within the TypeScript code in `shipping-order.controller.ts` may be failing due to changes in SQL syntax, reserved keywords, and default configurations in the newer version. Below, we outline the potential issues and provide guidance on how to fix them.

## Identified Issues and Fixes

### 1. Reserved Keywords
In MySQL 8.0, several new reserved keywords may conflict with existing column names or SQL syntax in your queries. For instance, if a column name matches a reserved keyword, it must be enclosed in backticks.

#### Example
If `order` is a column name, it will cause issues since `ORDER` is a reserved keyword.

**Current Code Snippet:**
```ts
const supplierName = await CargoInfoExcelUtil.selectShippingOrderSupplierInfo(parseData["shipping_contract_no"], parseData["crkbn"], req.user);
```

**Fix:**
Wrap reserved keywords in backticks in SQL queries.

**Updated SQL Query Example:**
```sql
SELECT * FROM `shipping_orders` WHERE `order` = ?;
```

### 2. Changes in Default SQL Modes
MySQL 8.0 has introduced stricter SQL modes by default. For example, `ONLY_FULL_GROUP_BY` is enabled, which may cause grouping queries to fail if they do not follow the strict rules.

#### Example
If you have a query that aggregates data but does not include all non-aggregated columns in the `GROUP BY` clause, it will fail.

**Current Code Snippet:**
```sql
SELECT `supplier`, COUNT(*) FROM `shipping_orders` GROUP BY `supplier`;
```

**Fix:**
Ensure all selected columns that are not aggregated are included in the `GROUP BY` clause.

**Updated SQL Query Example:**
```sql
SELECT `supplier`, COUNT(*) FROM `shipping_orders` GROUP BY `supplier`, `shipping_contract_no`;
```

### 3. Use of `NULL` Handling
MySQL 8.0 has improved handling of `NULL` values. Queries that rely on implicit conversion or comparison with `NULL` may behave differently.

#### Example
If you are checking for `NULL` values without explicit handling, this could lead to unexpected results.

**Current Code Snippet:**
```sql
SELECT * FROM `shipping_orders` WHERE `contract_no` = NULL;
```

**Fix:**
Use `IS NULL` for checking `NULL` values.

**Updated SQL Query Example:**
```sql
SELECT * FROM `shipping_orders` WHERE `contract_no` IS NULL;
```

### 4. Changes in JSON Functions
If your application interacts with JSON data, note that MySQL 8.0 has introduced new JSON functions and syntax changes that may affect existing JSON queries.

#### Example
If you are using JSON functions that rely on deprecated syntax, they may fail.

**Current Code Snippet:**
```sql
SELECT JSON_EXTRACT(data, '$.key') FROM `shipping_orders`;
```

**Fix:**
Ensure that you are using the correct JSON functions and syntax as per the new version.

**Updated SQL Query Example:**
```sql
SELECT JSON_UNQUOTE(JSON_EXTRACT(data, '$.key')) FROM `shipping_orders`;
```

### 5. Transaction Handling
While not a direct SQL query issue, ensure that the transaction handling code is compatible with any changes in the Sequelize ORM used with MySQL 8.0.

#### Example
Check for any deprecations or changes in transaction management methods in Sequelize documentation.

## Conclusion
Upon upgrading to MySQL 8.0, it's crucial to thoroughly test existing SQL queries for compatibility issues. The changes in reserved keywords, SQL modes, NULL handling, and JSON functions can lead to query failures. The examples provided above illustrate typical issues and their resolutions. Developers should review all database interactions in the application to ensure compliance with the new MySQL version.