# Report on SQL Query Failures after Upgrade to MySQL 8.0

## Overview

After upgrading from MySQL 5.7 to MySQL 8.0, several SQL queries in the TypeScript code may exhibit issues due to changes in SQL syntax, reserved keywords, and default behaviors in MySQL 8.0. This report identifies potential problems in the provided code and suggests how to update the queries to ensure compatibility.

---

## Identified Issues and Solutions

### 1. **Reserved Keywords**

#### Problem
In MySQL 8.0, certain keywords that were not reserved in previous versions may now cause conflicts. For instance, if the `office_no`, `driverNo`, or `drivingDate` fields are being used as identifiers, they may conflict with reserved keywords.

#### Example
If `driverNo` is used in a query, it might be treated as a reserved keyword:

```sql
SELECT * FROM some_table WHERE driverNo = ?
```

#### Solution
To avoid conflicts with reserved keywords, wrap identifiers in backticks:

```sql
SELECT * FROM some_table WHERE `driverNo` = ?
```

### 2. **Changes in Default SQL Modes**

#### Problem
MySQL 8.0 has stricter default SQL modes, and certain queries that were previously accepted might now throw errors or behave differently. For instance, the `NO_ZERO_DATE` mode is enabled by default, which could affect date handling.

#### Example
If a date is being inserted with a zero date, it may now fail:

```sql
INSERT INTO some_table (drivingDate) VALUES ('0000-00-00')
```

#### Solution
Ensure that valid date values are being used, or explicitly set the SQL mode to allow zero dates if absolutely necessary (not recommended):

```sql
SET sql_mode = '';
```

### 3. **Use of JSON Functions**

#### Problem
If there are any JSON-related queries or functions, their behavior might have changed. For instance, MySQL 8.0 introduced new JSON functions and modified existing ones.

#### Example
Using `JSON_EXTRACT` or `JSON_UNQUOTE` might behave differently:

```sql
SELECT JSON_UNQUOTE(JSON_EXTRACT(data, '$.key')) FROM some_table;
```

#### Solution
Review and test all JSON-related queries to ensure they still behave as expected. Update any such queries to use the latest syntax or functions if necessary.

### 4. **Deprecation of Certain Functions**

#### Problem
Some functions have been deprecated or removed in MySQL 8.0. For example, `PASSWORD()` and `OLD_PASSWORD()` functions are no longer available.

#### Example
If the code uses the `PASSWORD()` function:

```sql
SELECT PASSWORD('my_password');
```

#### Solution
Use `SHA2()` or other secure hashing functions instead:

```sql
SELECT SHA2('my_password', 256);
```

### 5. **Strict SQL Mode**

#### Problem
With strict SQL mode enabled, any attempt to insert a row that fails to meet constraints (like NOT NULL) will result in an error.

#### Example
Inserting a null value into a NOT NULL column:

```sql
INSERT INTO some_table (non_nullable_column) VALUES (NULL);
```

#### Solution
Check the data being inserted and ensure that it adheres to the table schema and constraints:

```sql
INSERT INTO some_table (non_nullable_column) VALUES ('valid_value');
```

---

## Conclusion

The upgrade from MySQL 5.7 to 8.0 introduces several potential issues that may cause existing queries to fail. The primary areas of concern include reserved keywords, changes in default SQL modes, JSON functions, deprecated functions, and strict SQL mode enforcement. 

To ensure smooth operation, the identified queries should be thoroughly reviewed, modified as needed, and tested in the new environment. This proactive approach will help mitigate any disruptions in application functionality due to the database upgrade.