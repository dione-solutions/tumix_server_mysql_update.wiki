# Report on SQL Query Failures after MySQL Upgrade from 5.7 to 8.0

## Overview
The transition from MySQL 5.7 to 8.0 has introduced several changes that may affect the SQL queries in the provided TypeScript code. Below, we will identify potential issues in the SQL queries and suggest modifications to ensure compatibility with MySQL 8.0.

## 1. Parameter Binding with `$` Syntax

### Problem
In MySQL 8.0, the `$` syntax for parameter binding may not be supported by default. The code currently uses this syntax to bind parameters in SQL queries.

### Example
```sql
where output_type = $output_type
```

### Suggested Update
Change the parameter binding syntax to use named parameters that are compatible with Sequelize. Use `:parameterName` instead of `$parameterName`.

#### Updated Query
```sql
where output_type = :output_type
```

### Mocked Example
Change:
```ts
where output_type = $output_type
```
To:
```ts
where output_type = :output_type
```

## 2. Handling of Reserved Keywords

### Problem
MySQL 8.0 has introduced stricter rules about reserved keywords. If any of the column names or table names used in the query are reserved keywords, it may lead to syntax errors.

### Example
Column names like `sort`, `order`, or `group` could potentially conflict.

### Suggested Update
Enclose table and column names with backticks to avoid conflicts with reserved keywords.

#### Updated Query
```sql
order by `office_attendance_output_no`
```

### Mocked Example
Change:
```sql
order by office_attendance_output_no
```
To:
```sql
order by `office_attendance_output_no`
```

## 3. `NULL` Handling in `WHERE` Clauses

### Problem
In MySQL 8.0, `NULL` comparisons should be handled carefully. Using `= NULL` or `!= NULL` will not yield expected results.

### Example
```sql
where deletedAt is null
```

### Suggested Update
Make sure to consistently use `IS NULL` or `IS NOT NULL` for checking against `NULL`.

#### Updated Query
```sql
where deletedAt IS NULL
```

### Mocked Example
No change is needed here as it is already correct, but ensure to maintain this syntax throughout.

## 4. Changes in Default Character Set and Collation

### Problem
MySQL 8.0 uses `utf8mb4` as the default character set. If the database or tables were created with an older character set, this may lead to issues with string comparisons or sorting.

### Suggested Update
Check the character set in your database and update it if necessary. Ensure that all string comparisons in queries are compatible with `utf8mb4`.

### Mocked Example
No direct query changes, but ensure that your database and table definitions are updated to use `utf8mb4`.

## 5. Deprecation of Certain Functions

### Problem
Some SQL functions may have been deprecated or changed in MySQL 8.0. For instance, the `GROUP BY` clause behavior has been changed to be more strict.

### Suggested Update
Review all functions used in the SQL queries and ensure they are still valid in MySQL 8.0. 

### Mocked Example
If using a GROUP BY clause, ensure that all selected columns are either aggregated or listed in the GROUP BY clause.

## Conclusion
The transition from MySQL 5.7 to 8.0 may affect the SQL queries in the provided code due to changes in parameter binding, reserved keywords, NULL handling, character sets, and function deprecations. By updating the parameter binding syntax, enclosing reserved keywords, ensuring proper NULL handling, checking character sets, and verifying function validity, the code can be made compatible with MySQL 8.0.

### Next Steps
1. Implement the suggested changes in the SQL queries.
2. Test the queries in a MySQL 8.0 environment to ensure they execute without errors.
3. Monitor for any additional issues that may arise from the upgrade.