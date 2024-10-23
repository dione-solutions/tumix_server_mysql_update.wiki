# SQL Query Migration Report for `tc-notice-carrier-info.controller.ts`

## Overview

This report identifies potential issues arising from the migration of the SQL database from version 5.7 to 8.0, specifically in the context of the TypeScript code provided. With this upgrade, certain SQL features and behaviors may have changed, leading to failures in existing queries. This document outlines the queries that may fail, the problems associated with them, and suggested resolutions.

## Identified Issues and Solutions

### 1. `selectNoticeList`

#### Problem
The `selectNoticeList` function utilizes the `TcNoticeInfo.selectNoticeList` method, which likely constructs a SQL query. If this method uses features deprecated or changed in 8.0, it could fail. For instance, behaviors around default values and type handling have changed.

#### Solution
Ensure that the SQL query is compliant with the new SQL mode defaults in MySQL 8.0. If the query uses `NULL` values or defaults, ensure that these are explicitly defined. 

#### Mocked Example
```sql
-- Old behavior (MySQL 5.7)
SELECT * FROM notices WHERE open_area_carrier = ? AND year = ? LIMIT ?;

-- Updated (MySQL 8.0)
SELECT * FROM notices WHERE open_area_carrier IS NOT NULL AND year = ? LIMIT ?;
```

### 2. `getNoticeDetail`

#### Problem
The `getNoticeDetail` method retrieves details for a specific notice. If the underlying SQL query does not handle the case where `noticeID` is `NULL` or if it utilizes implicit type conversion, it may throw an error in MySQL 8.0.

#### Solution
Add explicit checks for `NULL` values and ensure that the query handles all types correctly.

#### Mocked Example
```sql
-- Old behavior (MySQL 5.7)
SELECT * FROM notices WHERE id = ?;

-- Updated (MySQL 8.0)
SELECT * FROM notices WHERE id = COALESCE(?, -1); -- Using COALESCE to handle NULL
```

### 3. `getNoticeYear`

#### Problem
This method calls `TcNoticeInfo.getNoticeYear`, which may not have robust error handling for cases where the database returns no results or if there are changes in how results are aggregated.

#### Solution
Ensure that the query includes error handling and checks for empty results.

#### Mocked Example
```sql
-- Old behavior (MySQL 5.7)
SELECT year, COUNT(*) FROM notices GROUP BY year;

-- Updated (MySQL 8.0)
SELECT year, COUNT(*) FROM notices GROUP BY year WITH ROLLUP; -- Use WITH ROLLUP if needed
```

### 4. `getNoticeCreatedAt`

#### Problem
Similar to the previous methods, if `getNoticeCreatedAt` is querying timestamps, ensure that the query is compliant with strict SQL mode settings introduced in MySQL 8.0. 

#### Solution
Ensure that timestamps are handled correctly and that the query is robust against `NULL` values.

#### Mocked Example
```sql
-- Old behavior (MySQL 5.7)
SELECT created_at FROM notices WHERE id = ?;

-- Updated (MySQL 8.0)
SELECT created_at FROM notices WHERE id = ? AND created_at IS NOT NULL; -- Adding NULL check
```

### 5. `selectNoticeImage`

#### Problem
The `selectNoticeImage` method relies on file management that may have SQL queries embedded. Ensure that these queries are also compliant with MySQL 8.0 standards.

#### Solution
Review the SQL queries used in `FileUploadUtil.selectManagementFileInfo` for any deprecated features.

#### Mocked Example
```sql
-- Old behavior (MySQL 5.7)
SELECT * FROM files WHERE notice_no = ?;

-- Updated (MySQL 8.0)
SELECT * FROM files WHERE notice_no = ? AND notice_no IS NOT NULL; -- Adding NULL check
```

## Conclusion

This report highlights potential issues arising from the migration from MySQL 5.7 to 8.0 within the provided TypeScript code. By addressing the identified problems and applying the suggested solutions, the application should function correctly with the updated database version. It is crucial to thoroughly test all queries in a development environment after making these updates to ensure compliance and functionality.