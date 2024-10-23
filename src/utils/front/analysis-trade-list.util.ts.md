# Report on SQL Query Failures after MySQL Upgrade

## Overview
The provided TypeScript code interacts with a MySQL database using Sequelize ORM. After upgrading from MySQL version 5.7 to 8.0, several queries may fail due to deprecated features or changes in SQL syntax. This report identifies those queries, describes the issues, and provides suggestions for updating them.

### 1. Parameter Binding Syntax
**Failing Query Example:**
```ts
const sql = `
    SELECT
        d.driver_no
    FROM
        deck d
    WHERE
        d.office_no = $officeNo
        AND d.user_no = $userNo
        AND d.deletedAt IS NULL
`;
```
**Issue:**
The `$parameterName` syntax for binding parameters was not supported in MySQL 8.0. Instead, use the `:parameterName` syntax.

**Updated Query:**
```ts
const sql = `
    SELECT
        d.driver_no
    FROM
        deck d
    WHERE
        d.office_no = :officeNo
        AND d.user_no = :userNo
        AND d.deletedAt IS NULL
`;
```

### 2. Use of `now()`
**Failing Query Example:**
```sql
AND (cr2.deletedAt > now() OR cr2.deletedAt IS NULL)
```
**Issue:**
The `now()` function may behave differently in MySQL 8.0, particularly in contexts involving timezone settings.

**Updated Query:**
To ensure consistency across environments, it’s recommended to use `CURRENT_TIMESTAMP` instead:
```sql
AND (cr2.deletedAt > CURRENT_TIMESTAMP OR cr2.deletedAt IS NULL)
```

### 3. Handling of Null Values in Joins
**Failing Query Example:**
```sql
LEFT JOIN office o6
ON o6.office_no = tns5.carry_office_no
AND (tns5.deletedAt > now() OR tns5.deletedAt IS NULL)
```
**Issue:**
MySQL 8.0 has stricter rules regarding null values in join conditions.

**Updated Query:**
Add checks for null values explicitly:
```sql
LEFT JOIN office o6
ON o6.office_no = tns5.carry_office_no
AND tns5.deletedAt IS NULL
```

### 4. The `GROUP BY` Clause
**Failing Query Example:**
```sql
SELECT
    *
FROM
    table_name
GROUP BY
    column_name
```
**Issue:**
MySQL 8.0 enforces stricter SQL modes, which require that all non-aggregated columns in the `SELECT` clause be included in the `GROUP BY` clause.

**Updated Query:**
Make sure all selected columns are either aggregated or included in the `GROUP BY` clause:
```sql
SELECT
    column1,
    column2,
    COUNT(*)
FROM
    table_name
GROUP BY
    column1, column2
```

### 5. Deprecated Functions
**Failing Query Example:**
```sql
SELECT
    IFNULL(column_name, 'default_value')
FROM
    table_name
```
**Issue:**
Some functions may have been deprecated in MySQL 8.0.

**Updated Query:**
Replace deprecated functions with their alternatives, such as using `COALESCE`:
```sql
SELECT
    COALESCE(column_name, 'default_value')
FROM
    table_name
```

### Mocked Example of Query Update
**Original Query:**
```sql
SELECT
    d.driver_no
FROM
    deck d
WHERE
    d.office_no = $officeNo
    AND d.user_no = $userNo
    AND d.deletedAt IS NULL
```

**Updated Query:**
```sql
const sql = `
    SELECT
        d.driver_no
    FROM
        deck d
    WHERE
        d.office_no = :officeNo
        AND d.user_no = :userNo
        AND d.deletedAt IS NULL
`;
```

### Conclusion
The migration from MySQL 5.7 to 8.0 introduces several changes that require careful attention to SQL syntax and functions. The examples provided in this report serve as a guide for updating the failing SQL queries within the TypeScript code to ensure compatibility with the new database version. It is crucial to test each updated query thoroughly to confirm that they work as expected in the new environment.