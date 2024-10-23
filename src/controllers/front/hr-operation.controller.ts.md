# SQL Queries Update Report for MySQL 8.0 Compatibility

This report outlines the changes required to adapt the SQL queries within the TypeScript code from a MySQL 5.7 to a MySQL 8.0 environment. The changes are necessary due to various deprecations and changes introduced in MySQL 8.0.

## 1. **Deprecation of `GROUP BY` without Aggregation**

### Problem:
In MySQL 8.0, the SQL mode `ONLY_FULL_GROUP_BY` is enabled by default. This means that any column in the `SELECT` list must be either an aggregate function or included in the `GROUP BY` clause.

### Mocked Example:
```sql
SELECT driver_no, COUNT(*) 
FROM DriveRecTruck 
GROUP BY driver_no;
```

### Update:
Ensure that all selected columns are either aggregated or included in the `GROUP BY` clause.

### Fixed Query:
```sql
SELECT driver_no, COUNT(*) AS count 
FROM DriveRecTruck 
GROUP BY driver_no;
```

## 2. **Changes in `JSON` Functions Behavior**

### Problem:
MySQL 8.0 introduces stricter handling of JSON data types. Any attempt to use JSON functions on non-JSON data types will result in errors.

### Mocked Example:
```sql
SELECT JSON_EXTRACT(data_column, '$.key') 
FROM DriveRecTruck 
WHERE data_column IS NOT NULL;
```

### Update:
Ensure that the data being passed to JSON functions is indeed of the JSON type.

### Fixed Query:
```sql
SELECT JSON_EXTRACT(data_column, '$.key') 
FROM DriveRecTruck 
WHERE JSON_VALID(data_column);
```

## 3. **Default Character Set Changes**

### Problem:
MySQL 8.0 defaults to `utf8mb4`, which may cause issues if the previous schema was using a different character set.

### Mocked Example:
If you have table definitions like this:
```sql
CREATE TABLE DriveRecTruck (
    driver_no VARCHAR(255) CHARACTER SET latin1
);
```

### Update:
Review and update table definitions to ensure compatibility with `utf8mb4`.

### Fixed Query:
```sql
CREATE TABLE DriveRecTruck (
    driver_no VARCHAR(255) CHARACTER SET utf8mb4
);
```

## 4. **Removal of `sql_mode` Settings**

### Problem:
Certain `sql_mode` settings like `NO_ZERO_DATE` may cause issues if your application relies on zero dates.

### Mocked Example:
```sql
SET sql_mode = 'NO_ZERO_DATE';
```

### Update:
Review the application logic to ensure it handles dates correctly without relying on this mode.

### Fixed Query:
Remove the setting or adjust your date handling logic to avoid zero dates.

## 5. **Changes in `LIMIT` Clause Handling**

### Problem:
The behavior of the `LIMIT` clause has changed slightly, especially when using it with `OFFSET`.

### Mocked Example:
```sql
SELECT * FROM DriveRecTruck LIMIT 10 OFFSET 5;
```

### Update:
Ensure that the `LIMIT` and `OFFSET` values are properly managed. 

### Fixed Query:
```sql
SELECT * FROM DriveRecTruck LIMIT 5, 10;  -- OFFSET can be replaced with a limit start.
```

## 6. **Enhanced Security Features**

### Problem:
MySQL 8.0 includes enhanced security features, including default authentication plugins that may not be compatible with older clients.

### Mocked Example:
```sql
CREATE USER 'user'@'localhost' IDENTIFIED BY 'password';
```

### Update:
Specify the authentication plugin explicitly to ensure compatibility.

### Fixed Query:
```sql
CREATE USER 'user'@'localhost' IDENTIFIED WITH mysql_native_password BY 'password';
```

## Conclusion

Updating the SQL queries and table definitions to ensure compatibility with MySQL 8.0 involves addressing the changes in SQL modes, JSON handling, character sets, and ensuring the proper use of SQL features. Each of the examples provided demonstrates how to modify the existing SQL to work effectively in the new environment. It is crucial to test each change thoroughly to ensure functionality remains intact.