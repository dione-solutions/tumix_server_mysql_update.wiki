# SQL Query Update Report for Migration from MySQL 5.7 to 8.0

## Overview
The migration from MySQL 5.7 to 8.0 introduces several changes that can affect the SQL queries in the provided TypeScript code. This report identifies potential issues in the SQL queries and suggests updates to ensure compatibility with MySQL 8.0.

## Identified Issues and Suggested Fixes

### 1. `CURRENT_TIMESTAMP` Usage
**Issue**: In MySQL 8.0, the use of `CURRENT_TIMESTAMP` in an `INSERT` or `UPDATE` statement without a timezone may yield unexpected results due to timezone handling changes.

**Example**:
```ts
cargoNegotiation.setDataValue('agreement_datetime', sequelize.fn('CURRENT_TIMESTAMP'));
```

**Update**: Use `NOW()` instead of `CURRENT_TIMESTAMP` or explicitly define a timezone if necessary.
```ts
cargoNegotiation.setDataValue('agreement_datetime', sequelize.fn('NOW'));
```

### 2. Handling of `deletedAt` Columns
**Issue**: The query conditions involving `deletedAt` may not function as expected if the `deletedAt` column is not properly indexed, especially when using `IS NULL` checks.

**Example**:
```sql
LEFT OUTER JOIN supplier AS s ON s.supplier_no = d.supplier_no AND s.deletedAt IS NULL
```

**Update**: Ensure that `deletedAt` columns are indexed to improve performance. Alternatively, consider using a soft delete strategy that ensures `deletedAt` is always indexed.
```sql
LEFT OUTER JOIN supplier AS s ON s.supplier_no = d.supplier_no
WHERE s.deletedAt IS NULL
```

### 3. Use of `NOW()` in Queries
**Issue**: The function `NOW()` should be used carefully, as it may return different values in different contexts.

**Example**:
```sql
INSERT INTO review_answer (...) VALUES (now(), ...)
```

**Update**: Use `CURRENT_TIMESTAMP` directly in the SQL statement to ensure consistency across database calls.
```sql
INSERT INTO review_answer (...) VALUES (CURRENT_TIMESTAMP, ...)
```

### 4. Variable Binding Syntax
**Issue**: The variable binding syntax using `$variable_name` may not be recognized in some contexts in MySQL 8.0.

**Example**:
```sql
$reviewed_office_no
```

**Update**: Replace `$variable_name` with `:variable_name` for parameter binding.
```sql
:reviewed_office_no
```

### 5. Default Values for `deletedAt`
**Issue**: If `deletedAt` is a `DATETIME` type and not nullable, MySQL 8.0 may throw an error if an explicit value isn't provided during insertion.

**Example**:
```sql
deletedAt
```

**Update**: Ensure that when creating a record, the `deletedAt` field is explicitly set to `NULL` or has a default value.
```ts
deletedAt: null
```

### 6. Improved Error Handling
**Issue**: The error handling in the promise-based SQL queries does not provide detailed feedback on the nature of the error.

**Example**:
```ts
.catch(err => {
    console.trace('ApplicationErrorStackTrace');
    console.dir(err);
    reject(err);
});
```

**Update**: Enhance error logging to capture the SQL query and parameters being executed.
```ts
.catch(err => {
    console.error('SQL Error: ', {
        query: sql,
        parameters: bind,
        error: err
    });
    reject(err);
});
```

## Conclusion
The migration from MySQL 5.7 to 8.0 requires careful consideration of SQL queries to ensure compatibility. The identified issues in the provided TypeScript code can be resolved with the suggested updates. Testing should be conducted after making these changes to verify that the application functions as expected in the new database environment.