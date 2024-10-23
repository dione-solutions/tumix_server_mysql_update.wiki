# SQL Query Compatibility Report for MySQL 8.0 Migration

## Overview
After migrating from MySQL version 5.7 to 8.0, several SQL queries in the TypeScript code provided may fail due to changes in SQL syntax, reserved keywords, or behaviors in the new version. This report identifies the problematic queries and provides recommendations on how to update them for compatibility with MySQL 8.0.

## Problematic SQL Queries

### 1. Usage of `IFNULL` Function
#### Problem
The `IFNULL` function is commonly used to handle NULL values. However, the behavior of certain functions may differ in MySQL 8.0, which might lead to unexpected results.

#### Example
```sql
SELECT IFNULL(a.charge_amount, 0) AS charge_amount
```

#### Update
Ensure that the behavior is as expected by testing the output. If necessary, consider using `COALESCE`, which is more standard.

**Updated Query:**
```sql
SELECT COALESCE(a.charge_amount, 0) AS charge_amount
```

### 2. Use of `NOW()`
#### Problem
The `NOW()` function returns the current date and time. In MySQL 8.0, there may be issues with timezone handling.

#### Example
```sql
AND (self_sc.deletedAt > NOW() OR self_sc.deletedAt IS NULL)
```

#### Update
Use `CURRENT_TIMESTAMP` instead of `NOW()` for clarity and ensure consistent behavior across time zones.

**Updated Query:**
```sql
AND (self_sc.deletedAt > CURRENT_TIMESTAMP OR self_sc.deletedAt IS NULL)
```

### 3. Reserved Keywords
#### Problem
In MySQL 8.0, certain words may be reserved keywords. For example, the keyword `USER` can cause issues if used as an identifier.

#### Example
```sql
LEFT JOIN user u ON u.user_no = sr.user_no
```

#### Update
Use backticks to escape the identifier.

**Updated Query:**
```sql
LEFT JOIN `user` u ON u.user_no = sr.user_no
```

### 4. String Comparison and Collation
#### Problem
MySQL 8.0 enforces stricter rules for string comparison and collation. If the database has changed the default collation, it may lead to unexpected results.

#### Example
```sql
AND (CONCAT(u.last_name,' ',u.first_name) LIKE '%${cond.user_name}%' )
```

#### Update
Ensure that the collation is explicitly set if necessary.

**Updated Query:**
```sql
AND (CONCAT(u.last_name,' ',u.first_name) COLLATE utf8mb4_general_ci LIKE '%${cond.user_name}%' )
```

### 5. Use of `CAST`
#### Problem
The `CAST` function may have different behavior or performance implications in MySQL 8.0.

#### Example
```sql
CAST((sc.end_datetime + INTERVAL $review_day DAY) AS DATE)
```

#### Update
Test the query to ensure that it behaves as expected. If the original behavior is not as intended, consider alternative methods for date manipulation.

**Updated Query:**
```sql
DATE_ADD(sc.end_datetime, INTERVAL $review_day DAY)
```

### 6. Handling of NULL in Aggregation
#### Problem
Aggregations may behave differently with NULL values in MySQL 8.0.

#### Example
```sql
SELECT COUNT(ra.review_answer_no) 
FROM review_answer ra
WHERE ra.review_answer_no IS NOT NULL
```

#### Update
Consider using `COUNT(*)` instead of counting specific columns to avoid issues with NULLs.

**Updated Query:**
```sql
SELECT COUNT(*) 
FROM review_answer ra
WHERE ra.review_answer_no IS NOT NULL
```

## Conclusion
After migrating to MySQL 8.0, it is crucial to review and update the SQL queries accordingly to ensure compatibility and optimal performance. The examples above illustrate common issues and their resolutions. Testing each query after making changes is also recommended to validate the behavior in the new environment.