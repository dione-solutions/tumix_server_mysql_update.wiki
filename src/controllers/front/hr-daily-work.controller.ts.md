# Report on SQL Query Failures After Database Upgrade from MySQL 5.7 to 8.0

## Overview

The upgrade from MySQL version 5.7 to 8.0 introduces several changes that can affect existing SQL queries. This report identifies potential issues in the provided TypeScript code related to SQL queries and offers solutions to resolve them. 

### Common Issues in MySQL 8.0

1. **Default Authentication Plugin**: MySQL 8.0 uses `caching_sha2_password` as the default authentication plugin which might cause issues with older clients that expect `mysql_native_password`.
2. **Reserved Keywords**: Some identifiers that were allowed in MySQL 5.7 may become reserved keywords in 8.0, which can lead to syntax errors.
3. **SQL Modes**: Changes in SQL modes can affect how certain queries are executed, especially those involving strict SQL modes.
4. **Data Types and Functions**: New data types, functions, or changes to existing functions may lead to unexpected results or errors.

## Identified Issues in the Code

### 1. **Insert and Update Queries**

The methods `create`, `update`, and `delete` rely on the `DailyWorkUtil` utility, which likely contains SQL queries for inserting, updating, and deleting records. The following issues may arise:

- **Invalid Data Types**: Ensure that the data types being inserted match the new column definitions in the database. For example, if a column has changed from `DATETIME` to `TIMESTAMP`, the data format must be adjusted accordingly.

#### Mock Example

**Before (MySQL 5.7):**
```sql
INSERT INTO daily_work (office_no, name, work_start_time, work_leaves_time) VALUES (?, ?, ?, ?);
```

**After (MySQL 8.0):**
```sql
INSERT INTO daily_work (office_no, name, work_start_time, work_leaves_time) VALUES (?, ?, STR_TO_DATE(?, '%Y-%m-%d %H:%i:%s'), STR_TO_DATE(?, '%Y-%m-%d %H:%i:%s'));
```

**Explanation**: If the date format has changed in the database schema, it is important to use the correct function to convert strings to the appropriate date format.

### 2. **Use of Reserved Keywords**

If the database schema has columns that now conflict with reserved keywords in MySQL 8.0, you will need to escape them using backticks.

#### Mock Example

**Before (MySQL 5.7):**
```sql
SELECT * FROM daily_work WHERE name = ?;
```

**After (MySQL 8.0):**
```sql
SELECT * FROM daily_work WHERE `name` = ?;
```

**Explanation**: If `name` has become a reserved keyword, it must be enclosed in backticks.

### 3. **Data Validation and SQL Modes**

MySQL 8.0 has stricter SQL modes by default. Ensure that data being inserted or updated conforms to the constraints defined in the database. 

#### Mock Example

**Before (MySQL 5.7):**
```sql
UPDATE daily_work SET work_time = ? WHERE daily_work_no = ?;
```

**After (MySQL 8.0):**
```sql
UPDATE daily_work SET work_time = COALESCE(?, work_time) WHERE daily_work_no = ?;
```

**Explanation**: Using `COALESCE` to ensure that null values do not violate NOT NULL constraints.

### Summary of Changes Needed

1. **Review and Update SQL Queries**: Check all queries in `DailyWorkUtil` for compatibility with MySQL 8.0, particularly for data types and reserved keywords.
2. **Data Type Adjustments**: Ensure that the data types being used in queries match the updated definitions in the database schema.
3. **Enclose Reserved Keywords**: Use backticks for any identifiers that conflict with reserved keywords.
4. **Consider SQL Modes**: Adjust the query logic to comply with stricter SQL modes if necessary.

### Conclusion

The upgrade to MySQL 8.0 may require significant changes to the existing queries in the application. It is essential to thoroughly test all database interactions after making the necessary updates to ensure compatibility and correctness.