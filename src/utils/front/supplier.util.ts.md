# SQL Queries Migration Report for MySQL 8.0

## Overview
This report identifies SQL queries in the provided TypeScript code that are likely to fail due to changes in MySQL from version 5.7 to version 8.0. The report includes a description of the problem for each query, along with a mocked example and an explanation of how to update the query to ensure compatibility with the new database version.

### Common Issues with MySQL 8.0
1. **Reserved Keywords**: Some identifiers may have become reserved keywords. This can lead to syntax errors if they are used as identifiers without proper escaping.
2. **Changes in Default SQL Modes**: MySQL 8.0 has stricter default SQL modes which can affect the behavior of queries.
3. **Deprecation of Certain Features**: Some functions and features may have been deprecated or removed entirely.

## Identified Failing Queries

### 1. Use of `NULL` with `NOT` in `WHERE` Clauses
#### Problem
In MySQL 8.0, using `NULL` in comparisons can lead to unexpected results. The expression `column IS NOT NULL` should be used instead.

#### Example
```sql
WHERE office_no = $office_no AND (s.deletedAt > now() OR s.deletedAt IS NULL)
```

#### Update
Replace instances of `NULL` comparisons with `IS NULL` checks.
```sql
WHERE office_no = $office_no AND (s.deletedAt IS NULL OR s.deletedAt > NOW())
```

### 2. Use of `GROUP_CONCAT` with NULL Values
#### Problem
The result of `GROUP_CONCAT` may return `NULL` if all values are `NULL`. This behavior can lead to issues if not handled properly.

#### Example
```sql
(select GROUP_CONCAT(oso.service_option_no) from office_service_option oso where oso.office_no = s.supplier_office_no and oso.deletedAt is null) supplier_service_option_nos
```

#### Update
Ensure that the output is handled or replaced with a default value.
```sql
COALESCE((select GROUP_CONCAT(oso.service_option_no) from office_service_option oso where oso.office_no = s.supplier_office_no and oso.deletedAt is null), '') AS supplier_service_option_nos
```

### 3. Use of `IFNULL` Function
#### Problem
The `IFNULL` function may not behave as expected if it encounters a data type mismatch or if the logic is not clear.

#### Example
```sql
IFNULL(( SELECT ua.role FROM user_authority ua ...), 0) administrator
```

#### Update
Use `COALESCE` instead, which is more standard SQL and allows for more than two arguments.
```sql
COALESCE(( SELECT ua.role FROM user_authority ua ...), 0) AS administrator
```

### 4. Comparisons with `NOW()`
#### Problem
Using `NOW()` in comparisons can lead to issues with time zones and data types.

#### Example
```sql
AND (u.deletedAt > now() OR u.deletedAt IS NULL)
```

#### Update
Use `CURRENT_TIMESTAMP` instead of `NOW()` for clarity.
```sql
AND (u.deletedAt > CURRENT_TIMESTAMP OR u.deletedAt IS NULL)
```

### 5. Use of `LIMIT` and `OFFSET`
#### Problem
The `LIMIT` clause behavior has changed slightly, and care should be taken to ensure that pagination works as expected.

#### Example
```sql
LIMIT ${limit} OFFSET ${offset}
```

#### Update
Ensure that the syntax is correct and consider using `FETCH NEXT` for clarity.
```sql
LIMIT ${limit} OFFSET ${offset} -- This syntax is still valid but ensure it's tested
```

## Conclusion
Updating SQL queries for compatibility with MySQL 8.0 requires careful consideration of changes in SQL syntax, reserved keywords, and behaviors. The examples provided illustrate how to update the queries to work effectively in the new version. Testing should be performed to ensure that all queries return the expected results after modifications.

### Next Steps
1. Implement the changes in the codebase.
2. Run unit tests to verify that the queries function as expected.
3. Monitor for any unexpected behavior in the application post-deployment.