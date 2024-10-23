# Report on SQL Query Failures Due to Database Update from MySQL 5.7 to 8.0

## Overview
The migration from MySQL version 5.7 to 8.0 may introduce several breaking changes, particularly in SQL queries and functions that may not behave as expected in the new version. Below, we identify potential issues in the provided TypeScript code and offer solutions for each failing SQL query.

## Identified Issues and Solutions

### 1. JSON Handling
**Problem Description:**
In MySQL 8.0, JSON handling has become more strict. If any of the parameters being passed to the database are of type JSON, ensure they are well-formed. Any malformed JSON will throw errors.

**Mocked Example:**
```ts
const param = { open_area_general: true, year: 2022, limit: 10 };
```

**Solution:**
Ensure the `param` object is serialized correctly before passing it to the SQL queries. Review the JSON structure in the `TpNoticeInfo` methods to ensure compatibility.

### 2. Default Value Changes
**Problem Description:**
In MySQL 8.0, the default values for certain data types have changed. If any of the queries rely on default values (e.g., `NULL`), make sure that they are explicitly defined.

**Mocked Example:**
```sql
SELECT * FROM notices WHERE status = DEFAULT;
```

**Solution:**
Explicitly define default values in SQL queries rather than relying on implicit defaults. Update queries in your model functions to use explicit values.

### 3. Reserved Words
**Problem Description:**
MySQL 8.0 has introduced new reserved words. If any of your column names or table names conflict with these reserved words, it will lead to syntax errors.

**Mocked Example:**
```sql
SELECT * FROM `select`;  -- 'select' is a reserved word
```

**Solution:**
Change any conflicting names or wrap them in backticks. Review the schema and any SQL queries to ensure no conflicts with reserved keywords.

### 4. Character Set and Collation
**Problem Description:**
The default character set and collation have changed in MySQL 8.0. If any strings are being compared or stored, you might run into collation issues.

**Mocked Example:**
```sql
SELECT * FROM notices WHERE title = 'Some Title';  -- If collation doesn't match, this fails
```

**Solution:**
Set the collation explicitly in your SQL queries or ensure that the database and tables use a consistent character set and collation.

### 5. Changes in SQL Modes
**Problem Description:**
MySQL 8.0 has introduced stricter SQL modes which can affect how queries are executed. For example, queries that previously allowed for silent truncation may now throw errors.

**Mocked Example:**
```sql
INSERT INTO notices (title) VALUES ('A very long title that exceeds the character limit');  -- May fail under strict mode
```

**Solution:**
Adjust the SQL mode in your database configuration or ensure that data being inserted conforms to the expected limits.

## Conclusion
The transition from MySQL 5.7 to 8.0 requires careful auditing of SQL queries and their parameters. By addressing the identified issues related to JSON handling, default values, reserved words, character set and collation, and SQL modes, the application should function correctly in the updated environment. It is recommended to test each query thoroughly after making the necessary adjustments.