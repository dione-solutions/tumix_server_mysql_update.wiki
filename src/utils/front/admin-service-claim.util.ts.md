# Report on SQL Queries Failing After Database Update from MySQL 5.7 to 8.0

## Overview
The transition from MySQL 5.7 to 8.0 introduced several changes that can cause existing queries to fail. This report identifies the problematic SQL queries in the provided TypeScript code and offers solutions for updating them to work with MySQL 8.0.

## Identified Issues

### 1. **Use of `NOW()` in Queries**
**Problem:**
In MySQL 8.0, the way certain functions are interpreted may vary, and the use of `NOW()` can lead to unexpected behavior, especially in conditions involving `deletedAt`.

**Affected Query:**
```sql
AND (osc.deletedAt > NOW() OR osc.deletedAt IS NULL)
```

**Solution:**
Replace `NOW()` with `CURRENT_TIMESTAMP`, which is more explicit and may handle time zone shifts better.

**Updated Query:**
```sql
AND (osc.deletedAt > CURRENT_TIMESTAMP OR osc.deletedAt IS NULL)
```

### 2. **Use of String Binding with `$` Syntax**
**Problem:**
MySQL 8.0 has improved parsing for SQL queries, and the use of `$` for binding variables might create issues. This syntax is not standard and can lead to parsing errors.

**Affected Query:**
```sql
WHERE oso.office_no = $officeNo
```

**Solution:**
Change the binding to use named parameters (typically `:parameterName`) instead of `$`.

**Updated Query:**
```sql
WHERE oso.office_no = :officeNo
```

### 3. **Changes in JSON Handling**
**Problem:**
MySQL 8.0 has introduced new JSON functions and improved the existing ones. If any queries involve JSON data types, those may need updating.

**Affected Query:**
```sql
SELECT JSON_EXTRACT(data, '$.key') FROM table_name
```

**Solution:**
Make sure to use the correct syntax for JSON functions according to the MySQL 8.0 documentation. 

**Updated Query Example:**
```sql
SELECT JSON_UNQUOTE(JSON_EXTRACT(data, '$.key')) FROM table_name
```

### 4. **Use of `MIN()` in Subqueries**
**Problem:**
Subqueries using `MIN()` may behave differently in 8.0 due to changes in optimizer behavior. If you're facing performance issues or unexpected results, consider rewriting the query.

**Affected Query:**
```sql
SELECT
  min(oso2.office_service_option_no) 
FROM
  office_service_option AS oso2
```

**Solution:**
Reorganize the query to avoid the use of `MIN()` or ensure it is used in a proper context.

**Updated Query Example:**
```sql
SELECT
  oso2.office_service_option_no
FROM
  office_service_option AS oso2
WHERE
  oso2.office_no = :officeNo
ORDER BY
  oso2.office_service_option_no ASC
LIMIT 1
```

### 5. **Handling of NULL Values**
**Problem:**
The handling of `NULL` values has become stricter, and queries that rely on implicit conversions might fail.

**Affected Query:**
```sql
WHERE deletedAt IS NULL
```

**Solution:**
Explicitly check for `NULL` values using the `IS NULL` condition.

**Updated Query:**
```sql
WHERE deletedAt IS NULL
```

## Mocked Example for Updating a Query

### Original Query
```sql
SELECT
    o.service_option_no,
    o.unlimited_free_option_flag,
    o.free_limit_date
FROM office_service_option o
INNER JOIN (
    SELECT
        office_no,
        service_option_no,
        MIN(createdAt) AS latestAt
    FROM
        office_service_option sub_o
    WHERE
        office_no = $officeNo
    GROUP BY
        office_no,
        service_option_no
) sub_o
    ON o.office_no = sub_o.office_no AND o.service_option_no = sub_o.service_option_no AND sub_o.latestAt = o.createdAt
INNER JOIN service_option_master m
    ON o.service_option_no = m.service_option_no
        AND m.core_flag = 0
```

### Updated Query
```sql
SELECT
    o.service_option_no,
    o.unlimited_free_option_flag,
    o.free_limit_date
FROM office_service_option o
INNER JOIN (
    SELECT
        office_no,
        service_option_no,
        MAX(createdAt) AS latestAt
    FROM
        office_service_option sub_o
    WHERE
        office_no = :officeNo
    GROUP BY
        office_no,
        service_option_no
) sub_o
    ON o.office_no = sub_o.office_no AND o.service_option_no = sub_o.service_option_no AND o.createdAt = sub_o.latestAt
INNER JOIN service_option_master m
    ON o.service_option_no = m.service_option_no
        AND m.core_flag = 0
```

## Conclusion
The transition to MySQL 8.0 requires careful examination and updating of SQL queries. The changes outlined above address the most common issues that arise due to the new version's features and optimizations. By following the suggested updates, the application should function as expected without errors related to the database upgrade.