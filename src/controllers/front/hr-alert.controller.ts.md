# SQL Queries Migration Report for MySQL 8.0

This report identifies potential SQL queries in the provided TypeScript code that may fail due to the migration from MySQL 5.7 to MySQL 8.0. Each identified issue is detailed along with a mocked example and a suggested solution.

## 1. JSON Data Type Handling

### Problem
MySQL 8.0 has improved JSON support, but if any queries were using JSON improperly or without consideration of new functions, they might fail. 

#### Example
If the code uses `JSON_EXTRACT` or similar functions without checking the data type, it might throw errors.

**Current Code Example:**
```sql
SELECT JSON_EXTRACT(data, '$.key') AS value FROM table_name WHERE office_no = :office_no;
```

### Solution
Ensure the JSON is properly formatted and consider using `JSON_UNQUOTE` to avoid issues with JSON string handling.

**Updated Code Example:**
```sql
SELECT JSON_UNQUOTE(JSON_EXTRACT(data, '$.key')) AS value FROM table_name WHERE office_no = :office_no;
```

## 2. Default Character Set Changes

### Problem
MySQL 8.0 defaults to `utf8mb4` for the character set. If the application was using `utf8`, there may be compatibility issues, especially with string length and data truncation.

### Solution
Check all database tables and columns for character set definitions, and explicitly set them to `utf8mb4` if needed.

**Updated Example:**
```sql
ALTER TABLE table_name CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

## 3. Removal of Deprecated Features

### Problem
Some features deprecated in MySQL 5.7 have been removed in 8.0, such as `LIMIT without ORDER BY` in certain contexts. 

**Current Code Example:**
```sql
SELECT * FROM table_name LIMIT 10;
```

### Solution
Always use `ORDER BY` with `LIMIT`. 

**Updated Code Example:**
```sql
SELECT * FROM table_name ORDER BY id LIMIT 10;
```

## 4. Changes in SQL Modes

### Problem
MySQL 8.0 has stricter SQL modes by default. If the application relies on implicit conversions or other less strict behaviors, it might break.

### Solution
Review the SQL modes set in the database and adjust the application logic accordingly. If necessary, modify the SQL mode temporarily for specific queries.

**Example to Alter SQL Mode:**
```sql
SET GLOBAL sql_mode = 'STRICT_TRANS_TABLES,NO_ENGINE_SUBSTITUTION';
```

## 5. Indexing Changes

### Problem
MySQL 8.0 has improved indexing capabilities, but if queries depend on certain indexing behaviors from 5.7, they may not perform as expected.

### Solution
Review and adjust the indexing strategy based on the new features. 

**Example Query:**
```sql
SELECT * FROM table_name WHERE indexed_column = :value;
```

### Updated Indexing Strategy
Ensure the indexing is optimal for the new query patterns, possibly using new indexing features like invisible indexes.

**Updated Example:**
```sql
CREATE INDEX idx_example ON table_name (indexed_column) INVISIBLE;
```

## 6. Handling of NULL Values

### Problem
MySQL 8.0 has improved how NULL values are handled, which may lead to unexpected results in queries that do not explicitly handle NULLs.

### Solution
Ensure that queries explicitly handle NULL values using `IS NULL` or `IS NOT NULL` checks.

**Current Code Example:**
```sql
SELECT * FROM table_name WHERE optional_column = value;
```

**Updated Code Example:**
```sql
SELECT * FROM table_name WHERE (optional_column = value OR optional_column IS NULL);
```

## Conclusion

The migration from MySQL 5.7 to 8.0 introduces several changes that may impact the existing queries in your TypeScript application. It is crucial to audit the SQL queries for compatibility with the new features and behaviors of MySQL 8.0. The examples provided in this report should guide you in updating the queries to ensure they function correctly in the new environment.