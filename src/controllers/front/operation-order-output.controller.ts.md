# Report on SQL Query Failures After MySQL Upgrade from 5.7 to 8.0

## Overview

After upgrading the SQL database from version 5.7 to 8.0, certain SQL queries in the `operation-order-output.controller.ts` file are failing. This report identifies the potential problems in the SQL logic and provides suggested updates to ensure compatibility with the new database version.

### Common Issues with MySQL 8.0

1. **Strict SQL Mode**: MySQL 8.0 has stricter SQL mode settings by default, which may affect the behavior of queries that rely on implicit data type conversions.
2. **Reserved Words**: Some identifiers may now be reserved words in MySQL 8.0, causing queries that use them without proper escaping to fail.
3. **Default Authentication Plugin**: MySQL 8.0 uses a new default authentication plugin (caching_sha2_password), which may lead to connection issues if the client does not support it.

## Identified Issues

### 1. Implicit Data Type Conversions

#### Problem
In the `proc` method, the code uses variables from `parseData` to construct SQL queries. If these variables are not in the expected format (e.g., strings instead of integers), the queries may fail.

#### Suggested Fix
Ensure that data types are explicitly converted before being used in SQL queries. For example, if `working_time_no` is expected to be an integer, convert it explicitly:

```ts
const working_time_no = parseInt(parseData["working_time_no"], 10);
```

### 2. Use of Reserved Words

#### Problem
If any of the column names or table names in the SQL queries are reserved words, they need to be properly escaped.

#### Suggested Fix
Wrap any reserved words in backticks. For example, if `output_date` is a column name, ensure it is wrapped:

```sql
SELECT * FROM `table_name` WHERE `output_date` = :output_date
```

### 3. Changes in SQL Mode

#### Problem
If your queries rely on non-standard behaviors (like allowing NULLs in non-nullable columns), they may fail under the new strict SQL mode.

#### Suggested Fix
Adjust the SQL mode settings or modify the queries to comply with the new rules. If your application logic allows for NULL values, ensure that your database schema reflects this.

## Mocked Example of SQL Query

### Original Query
Suppose the following SQL query is used to fetch operation order data:

```sql
SELECT * FROM operation_orders WHERE output_date = :output_date;
```

### Updated Query
To comply with MySQL 8.0 changes, update it as follows:

```sql
SELECT * FROM `operation_orders` WHERE `output_date` = :output_date;
```

### Explanation
In this example, the table name `operation_orders` and the column `output_date` are wrapped in backticks to prevent issues if they are reserved words in MySQL 8.0.

## Conclusion

The upgrade to MySQL 8.0 introduces several changes that may affect the SQL queries in the `operation-order-output.controller.ts` file. By addressing implicit type conversions, escaping reserved words, and ensuring compliance with the new SQL mode, the code can be updated to function correctly with the new database version. It is recommended to thoroughly test the updated queries to confirm that they work as intended.