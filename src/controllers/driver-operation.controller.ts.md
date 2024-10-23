# SQL Query Update Report for TypeScript Code

## Overview

This report identifies potential SQL queries in the provided TypeScript code that may fail after an update from MySQL version 5.7 to 8.0. Each identified query will include a description of the problem, a mocked example, and an explanation of how to update the query to ensure compatibility with the new database version.

### 1. **Access Token Check Query**
**Location:** `DriverDaoUtil.checkAccessToken(accessToken)`

**Problem:** The method may be affected by changes in SQL modes and stricter validation in MySQL 8.0. If the access token is not properly validated, it may return unexpected results.

**Mocked Example:**
```sql
SELECT driver_no FROM drivers WHERE access_token = ?;
```

**Update Suggestion:** Ensure that the SQL mode is set to allow for the intended behavior or modify the query to handle edge cases explicitly. 

**Updated Query:**
```sql
SELECT driver_no FROM drivers WHERE access_token = ? AND deleted_flag = 0;
```

### 2. **Working Time Query**
**Location:** `DriverDaoUtil.getWorkingTimeByNo(driverNo, workingTimeNo, ins)`

**Problem:** Queries with nested associations may fail due to changes in how MySQL 8.0 handles joins and relationships.

**Mocked Example:**
```sql
SELECT * FROM working_times WHERE driver_no = ? AND working_time_no = ?;
```

**Update Suggestion:** Use explicit JOIN clauses if using ORM or ensure the associations are correctly defined.

**Updated Query:**
```sql
SELECT wt.* 
FROM working_times wt 
JOIN drivers d ON wt.driver_no = d.driver_no 
WHERE wt.driver_no = ? AND wt.working_time_no = ? AND wt.deleted_flag = 0;
```

### 3. **Operation Setting Query**
**Location:** `DriverDaoUtil.getOperationSettingIgnoreStatus(driverNo, workStartDate, workingTimeNo)`

**Problem:** Similar to the working time query, this query may also have issues with the way it handles NULL values or joins.

**Mocked Example:**
```sql
SELECT * FROM operation_settings WHERE driver_no = ? AND working_time_no = ?;
```

**Update Suggestion:** Ensure that the query filters out deleted records.

**Updated Query:**
```sql
SELECT * FROM operation_settings 
WHERE driver_no = ? AND working_time_no = ? AND deleted_flag = 0;
```

### 4. **Driver Info Query**
**Location:** `DriverDaoUtil.getDriverInfo(driverNo, ['office'])`

**Problem:** The query may fail if it does not account for deleted records or if the relationships are not properly defined in the ORM.

**Mocked Example:**
```sql
SELECT * FROM drivers WHERE driver_no = ?;
```

**Update Suggestion:** Add a condition to filter out deleted records.

**Updated Query:**
```sql
SELECT * FROM drivers WHERE driver_no = ? AND deleted_flag = 0;
```

### 5. **Timeline Query**
**Location:** `DriverDaoUtil.getTimelineForDriverAndDate(driverNo, workStartDate)`

**Problem:** The timeline query may not properly handle date formats or timezones, which could lead to unexpected results.

**Mocked Example:**
```sql
SELECT * FROM timelines WHERE driver_no = ? AND DATE(work_start_time) = DATE(?);
```

**Update Suggestion:** Explicitly handle date comparisons and ensure timezone consistency.

**Updated Query:**
```sql
SELECT * FROM timelines 
WHERE driver_no = ? AND DATE(CONVERT_TZ(work_start_time, 'UTC', 'SYSTEM')) = DATE(?);
```

### Conclusion

The upgrade from MySQL 5.7 to 8.0 introduces several changes that may affect the behavior of existing SQL queries. The suggested updates focus on ensuring proper handling of deleted records, validating data more strictly, and managing date and time formats correctly. It is essential to test each query after making updates to ensure that they function as expected in the new environment.