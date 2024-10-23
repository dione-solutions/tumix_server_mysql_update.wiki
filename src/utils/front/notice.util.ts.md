# SQL Queries Update Report for MySQL 8.0 Compatibility

## Overview

After the upgrade from MySQL version 5.7 to 8.0, several SQL queries in the TypeScript code may fail due to changes in SQL syntax, reserved keywords, or function behaviors. Below are the identified issues and proposed solutions for each SQL query within the `TcNoticeInfo` class.

### 1. `selectNoticeList` Method

#### Problem:
The query in `selectNoticeList` uses `NOW()` and `DATE_FORMAT`, which have seen changes in MySQL 8.0. Moreover, the use of `LIMIT` may need clarification with respect to the context in which it is used.

#### Updated SQL Query:
```sql
SELECT
    *
FROM notice AS NOTICE_TABLE
WHERE
    NOTICE_TABLE.deletedAt IS NULL
    AND NOTICE_TABLE.open_datetime < CURRENT_TIMESTAMP
    AND CURRENT_TIMESTAMP <= NOTICE_TABLE.close_datetime
    ${open_area_carrier_cond}
    ${year_cond}
ORDER BY
    NOTICE_TABLE.open_datetime DESC,
    NOTICE_TABLE.createdAt DESC
LIMIT ${limit};
```

#### Explanation:
- **`NOW()`** is replaced with **`CURRENT_TIMESTAMP`** for better readability and compliance with SQL standards.
- Ensure that `LIMIT` is correctly applied and aligned with the rest of the SQL syntax.

### 2. `getNoticeDetail` Method

#### Problem:
Similar to the previous method, this query uses `NOW()`, which should be updated. Additionally, it assumes that `noticeID` is sanitized and may lead to SQL injection if not handled properly.

#### Updated SQL Query:
```sql
SELECT
    *
FROM notice AS NOTICE_TABLE
WHERE
    NOTICE_TABLE.deletedAt IS NULL
    AND NOTICE_TABLE.notice_no = :noticeID;
```

#### Explanation:
- Use **parameterized queries** (i.e., `:noticeID`) to prevent SQL injection.
- Replace `NOW()` with `CURRENT_TIMESTAMP` if necessary for consistency across the codebase.

### 3. `getNoticeYear` Method

#### Problem:
This method also uses `NOW()` and `DATE_FORMAT`, which may cause issues with the new version.

#### Updated SQL Query:
```sql
SELECT 
    DATE_FORMAT(open_datetime, '%Y') AS year, COUNT(open_datetime) AS count
FROM notice
WHERE 
    open_datetime <= CURRENT_TIMESTAMP
    AND CURRENT_TIMESTAMP <= close_datetime
    AND deletedAt IS NULL
    AND open_area_carrier = 1
GROUP BY DATE_FORMAT(open_datetime, '%Y');
```

#### Explanation:
- Replace `NOW()` with `CURRENT_TIMESTAMP` for consistency.
- Ensure that the GROUP BY clause aligns with the new SQL standards.

### 4. `getNoticeCreatedAt` Method

#### Problem:
Similar to previous methods, this query uses `NOW()` and has a potential for SQL injection with the way it is structured.

#### Updated SQL Query:
```sql
SELECT 
    * 
FROM
    notice 
WHERE
    open_datetime <= CURRENT_TIMESTAMP 
    AND CURRENT_TIMESTAMP <= close_datetime
    AND deletedAt IS NULL 
    AND open_area_carrier = 1 
ORDER BY
    createdAt DESC 
LIMIT 1;
```

#### Explanation:
- Replace `NOW()` with `CURRENT_TIMESTAMP`.
- Ensure that `LIMIT` is used correctly.

## Conclusion

These changes address the compatibility issues with MySQL 8.0. It is crucial to test these queries after modifications to ensure they perform as expected. Additionally, consider implementing comprehensive logging and error handling to capture any issues that arise during runtime.