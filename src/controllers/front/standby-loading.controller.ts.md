# Report on SQL Update Issues from MySQL 5.7 to 8.0

## Overview

The transition from MySQL version 5.7 to 8.0 has introduced several changes that may affect existing SQL queries. This report identifies potential issues within the provided TypeScript code and suggests necessary updates to ensure compatibility with MySQL 8.0.

## Identified Issues

### 1. **Deprecation of `GROUP BY` behavior**

#### Problem
In MySQL 8.0, the behavior of `GROUP BY` has been made stricter. If any columns in the `SELECT` statement are not aggregated or included in the `GROUP BY` clause, an error will be thrown. This change could affect any queries that rely on the old behavior, where non-aggregated columns were allowed.

#### Mocked Example
```sql
SELECT driver_no, COUNT(*) FROM loading GROUP BY driver_no;
```
In MySQL 5.7, this would execute without error, but in MySQL 8.0, it would require all selected columns to be either aggregated or listed in the `GROUP BY` clause.

#### Suggested Update
Ensure that all selected columns in queries using `GROUP BY` are either part of the `GROUP BY` clause or aggregated properly.

### 2. **Changes in JSON Functions**

#### Problem
MySQL 8.0 has introduced new JSON functions and deprecated some older ones. If the code relies on JSON functions that have been changed or removed, it will lead to runtime errors.

#### Mocked Example
If the code uses:
```sql
SELECT JSON_EXTRACT(data, '$.field') FROM table_name;
```
This should be updated to use the new functions or syntax if applicable.

#### Suggested Update
Review and update JSON functions to use the latest syntax and ensure compatibility with the new version.

### 3. **Default Authentication Plugin Change**

#### Problem
MySQL 8.0 defaults to the `caching_sha2_password` authentication plugin, whereas MySQL 5.7 used `mysql_native_password`. This change can lead to authentication failures if the application does not support the new plugin.

#### Mocked Example
An application that connects to the database might fail if it does not support the new authentication method:
```ts
const sequelize = new Sequelize('database', 'username', 'password', {
    dialect: 'mysql',
    // add the following if necessary
    dialectOptions: {
        authPlugins: {
            mysql_native_password: () => {
                return 'password';
            }
        }
    }
});
```

#### Suggested Update
If the application uses the default authentication plugin, consider configuring the connection to explicitly use the `mysql_native_password` plugin or update the user to support the new plugin.

### 4. **Changes in `LIMIT` Clause Behavior**

#### Problem
In MySQL 8.0, using `LIMIT` without an `ORDER BY` clause is considered non-deterministic. Queries that rely on `LIMIT` without ordering may return unpredictable results.

#### Mocked Example
```sql
SELECT * FROM loading LIMIT 10;
```
This query may yield different results in MySQL 8.0 without an `ORDER BY`.

#### Suggested Update
Always include an `ORDER BY` clause when using `LIMIT` to ensure consistent and predictable results.

### 5. **Handling of NULL Values in Indexes**

#### Problem
MySQL 8.0 has improved handling of NULL values in indexes. This could lead to unexpected behavior if the existing code relies on the previous handling of NULLs.

#### Mocked Example
Queries that depend on the presence of NULLs in indexed columns may behave differently:
```sql
SELECT * FROM loading WHERE column IS NULL;
```

#### Suggested Update
Review queries that involve NULL comparisons and ensure that they are indexed appropriately, or modify the queries to account for the new behavior.

## Conclusion

The transition from MySQL 5.7 to 8.0 introduces several important changes that could impact the provided TypeScript code. Each identified issue requires careful review and testing to ensure compatibility with the new database version. It is essential to update the SQL queries accordingly and test them in the context of the application to prevent runtime errors and ensure expected behavior.