# Report on SQL Query Failures after Database Upgrade from MySQL 5.7 to 8.0

## Overview

The code in `cargo-dispatch-deck-add-driver.controller.ts` interacts with a SQL database using Sequelize ORM. After upgrading from MySQL 5.7 to 8.0, certain SQL queries may have started to fail due to changes in SQL syntax, reserved keywords, and default behaviors in MySQL 8.0. This report identifies potential issues in the code and provides suggestions for updates.

---

## Identified Problems and Suggested Fixes

### 1. Reserved Keywords

#### Problem
MySQL 8.0 has introduced stricter rules regarding reserved keywords. If any of the fields or table names in the SQL queries are reserved keywords, they will cause syntax errors.

#### Example
Suppose `dispatch_date`, `dispatch_mode`, or `driver_list` is a reserved keyword in MySQL 8.0.

#### Solution
Wrap reserved keywords in backticks. For example:

```sql
SELECT * FROM `table` WHERE `dispatch_date` = ?
```

### 2. JSON Handling

#### Problem
MySQL 8.0 has improved support for JSON data types. If any JSON queries were written without considering the new syntax or functions, they may fail.

#### Example
In earlier versions, JSON fields could be accessed using `->` or `->>`. Ensure any queries using JSON have the correct syntax.

#### Solution
Use JSON functions correctly. For example, if accessing a JSON field:

```sql
SELECT JSON_EXTRACT(column, '$.key') FROM table
```

### 3. Default Authentication Plugin

#### Problem
MySQL 8.0 uses `caching_sha2_password` as the default authentication plugin. If the Sequelize connection is not set up to handle this, it may result in authentication errors.

#### Solution
Ensure that the Sequelize connection is configured to use the correct authentication method. You can specify this in your Sequelize configuration:

```ts
const sequelize = new Sequelize('database', 'username', 'password', {
  host: 'localhost',
  dialect: 'mysql',
  dialectOptions: {
    authPlugins: {
      mysql_native_password: true
    }
  }
});
```

### 4. Changes in SQL Mode

#### Problem
MySQL 8.0 has a different default SQL mode that can affect query execution. For example, `STRICT_TRANS_TABLES` may cause inserts or updates to fail if not all fields are provided.

#### Solution
Review the SQL mode settings in MySQL 8.0 and adjust your queries accordingly. If you need to allow null values for non-mandatory fields, ensure your application logic and SQL queries are aligned with the new mode.

---

## Mocked Example of a Failing Query

### Original Query

```ts
const driverList = await OperationStartUtil.getUnsetDriverInfo(
    parseData["dispatch_date"], parseData["dispatch_mode"], user, tran);
```

### Updated Query

Assuming `dispatch_date` is a reserved keyword:

```ts
const driverList = await OperationStartUtil.getUnsetDriverInfo(
    parseData["`dispatch_date`"], parseData["`dispatch_mode`"], user, tran);
```

### Explanation
By wrapping the field names in backticks, we ensure that they are treated as identifiers rather than reserved keywords, preventing SQL syntax errors.

---

## Conclusion

After upgrading to MySQL 8.0, it is crucial to review and update SQL queries to comply with the new rules and behaviors. The key areas to focus on include reserved keywords, JSON handling, authentication settings, and SQL modes. By addressing these issues, the application should function correctly with the updated database version.