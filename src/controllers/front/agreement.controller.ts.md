# SQL Migration Report: Compatibility Issues with MySQL 8.0

## Overview

After upgrading from MySQL 5.7 to MySQL 8.0, certain SQL queries in the TypeScript code have started to fail. This report outlines the identified issues, provides mock examples, and suggests updates to ensure compatibility with the new database version.

## Identified Issues

### 1. JSON Functions

#### Problem
MySQL 8.0 has introduced stricter rules regarding JSON data types. The code appears to handle JSON data without explicitly validating it, which may cause errors when the data structure is not as expected.

#### Example
```ts
if (req.body.requestJson) {
    parseData = JSON.parse(req.body.requestJson);
} else {
    parseData = req.body;
}
```

#### Suggested Update
Use `JSON_VALID` to ensure that the JSON is valid before parsing:
```ts
if (req.body.requestJson && JSON.parse(req.body.requestJson)) {
    parseData = JSON.parse(req.body.requestJson);
} else {
    parseData = req.body;
}
```

### 2. Default Values for Generated Columns

#### Problem
In MySQL 8.0, the default value for generated columns cannot be dynamic expressions that rely on other columns. If any model uses generated columns, it must be updated.

#### Example
```sql
CREATE TABLE example (
    id INT AUTO_INCREMENT PRIMARY KEY,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

#### Suggested Update
Ensure that any generated columns do not use functions as default values. Modify the table schema to remove such dependencies:
```sql
CREATE TABLE example (
    id INT AUTO_INCREMENT PRIMARY KEY,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```
Then, manage updates to `updated_at` in application logic instead of relying on the database.

### 3. SQL Mode Changes

#### Problem
MySQL 8.0 has introduced stricter SQL modes by default. This may lead to issues with queries that rely on deprecated behavior or implicit conversions.

#### Example
Queries that assume relaxed rules for data types or NULL handling may fail:
```sql
SELECT * FROM users WHERE username = NULL;
```

#### Suggested Update
Replace `NULL` checks with `IS NULL`:
```sql
SELECT * FROM users WHERE username IS NULL;
```

### 4. String Comparisons

#### Problem
MySQL 8.0 is more sensitive to character set and collation mismatches, which can lead to unexpected results in queries that compare string columns.

#### Example
```sql
SELECT * FROM users WHERE username = 'john_doe';
```

#### Suggested Update
Ensure that the collation of the string literals matches that of the columns:
```sql
SELECT * FROM users WHERE username COLLATE utf8mb4_general_ci = 'john_doe';
```

### 5. Handling of Reserved Keywords

#### Problem
Some keywords that were not reserved in MySQL 5.7 are reserved in MySQL 8.0. Using these keywords as identifiers can lead to syntax errors.

#### Example
```sql
SELECT * FROM `order`;
```

#### Suggested Update
Escape reserved keywords properly or rename the columns/tables:
```sql
SELECT * FROM `orders`; // Rename table to avoid conflict
```

## Conclusion

The upgrade from MySQL 5.7 to 8.0 introduces several changes that can affect the existing SQL logic in the application. The identified issues primarily revolve around stricter JSON handling, default values for generated columns, SQL mode changes, string comparisons, and reserved keywords. 

By implementing the suggested updates, the application can maintain compatibility with MySQL 8.0 and ensure smoother operation. It is advisable to thoroughly test each query after making these changes to confirm that they function as expected.