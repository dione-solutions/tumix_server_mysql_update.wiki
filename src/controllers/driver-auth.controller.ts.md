# SQL Query Migration Report for MySQL 8.0

## Overview
After upgrading from MySQL version 5.7 to 8.0, certain SQL queries may fail due to changes in the database engine’s behavior and SQL syntax handling. Below is a report detailing the problematic queries identified in the `driver-auth.controller.ts` file, along with suggested updates to ensure compatibility with MySQL 8.0.

### 1. JSON Functions and Data Types

**Problem:**
In MySQL 8.0, JSON functions have stricter requirements regarding data types. If any JSON-related queries were present, they might fail if the data types do not match the expected formats.

**Example:**
If a query was trying to use JSON functions on a string that was not valid JSON, it would previously yield a warning but now may throw an error.

**Suggested Update:**
Ensure that any data being processed as JSON is valid. For example, if you are using `JSON_EXTRACT`, make sure the data is of type JSON.

**Mocked Example:**
```sql
-- Before
SELECT JSON_EXTRACT(data, '$.key') FROM table WHERE id = 1;

-- After
SELECT JSON_EXTRACT(CAST(data AS JSON), '$.key') FROM table WHERE id = 1;
```

### 2. Default Authentication Plugin Changed

**Problem:**
MySQL 8.0 uses `caching_sha2_password` as the default authentication plugin, which can cause connection issues if the client does not support it.

**Suggested Update:**
Update your MySQL connection settings to specify the `mysql_native_password` plugin if compatibility issues arise.

**Mocked Example:**
```js
// Before
const sequelize = new Sequelize('database', 'username', 'password', {
    host: 'localhost',
    dialect: 'mysql'
});

// After
const sequelize = new Sequelize('database', 'username', 'password', {
    host: 'localhost',
    dialect: 'mysql',
    dialectOptions: {
        connection: {
            authPlugins: {
                mysql_native_password: true
            }
        }
    }
});
```

### 3. Handling of Reserved Keywords

**Problem:**
MySQL 8.0 has introduced new reserved keywords. If any of the SQL queries contain column names or table names that are now reserved keywords, they may fail.

**Suggested Update:**
Enclose any reserved keywords in backticks to avoid conflicts.

**Mocked Example:**
```sql
-- Before
SELECT * FROM driver where order = 'some_value';

-- After
SELECT * FROM driver WHERE `order` = 'some_value';
```

### 4. Strict Mode Changes

**Problem:**
MySQL 8.0 has stricter SQL modes by default, which can lead to errors when inserting or updating records with invalid data types or formats.

**Suggested Update:**
Ensure that data types match the column definitions in the database schema. Implement validation checks before executing SQL queries.

**Mocked Example:**
```js
// Before
await DriverDaoUtil.updateDriverToken(driverTokenData.driver_token_no, { refresh_token: null });

// After
if (refreshToken) {
    await DriverDaoUtil.updateDriverToken(driverTokenData.driver_token_no, { refresh_token: refreshToken });
} else {
    throw new ApplicationError("Refresh token cannot be null");
}
```

### 5. Deprecation of Certain Functions

**Problem:**
Some functions that were deprecated in MySQL 5.7 may have been removed entirely in 8.0, leading to errors when called.

**Suggested Update:**
Review the MySQL documentation for deprecated functions, and replace them with their recommended alternatives.

**Mocked Example:**
```sql
-- Before
SELECT IFNULL(column, 'default_value') FROM table;

-- After
SELECT COALESCE(column, 'default_value') FROM table;
```

### Conclusion
The transition from MySQL 5.7 to 8.0 may result in various issues stemming from stricter type checks, reserved keywords, and function deprecations. It is essential to review and update SQL queries accordingly to ensure compatibility with the new version. The examples provided in this report should serve as a guide for making these necessary adjustments.