# Report on SQL Query Failures After MySQL Upgrade from 5.7 to 8.0

## Overview

After upgrading the MySQL database from version 5.7 to 8.0, several SQL queries present in the TypeScript code within the `driver-schedule.controller.ts` file are likely to fail. The primary issues stem from changes in SQL syntax, reserved keywords, and stricter SQL modes introduced in MySQL 8.0. Below is a detailed report on the problematic queries, including examples of how they should be updated.

---

## 1. Access Token Check

### Problem Description
The method `checkAccessToken` in `DriverDaoUtil` might be using SQL syntax that has become stricter or deprecated in MySQL 8.0.

### Mocked Example
```sql
SELECT driver_no FROM drivers WHERE access_token = ? AND deleted_flag = 0;
```

### Suggested Update
Ensure that the query does not use reserved keywords and is compatible with SQL modes. For example:
```sql
SELECT driver_no FROM drivers WHERE access_token = ? AND deleted_flag = 0;
```
Check that `deleted_flag` is not a reserved keyword in your context. If it is, consider renaming it or using backticks.

---

## 2. Fetching Driver Information

### Problem Description
The query to retrieve driver information might be failing due to stricter checks on NULL values or changes in default SQL modes.

### Mocked Example
```sql
SELECT * FROM drivers WHERE driver_no = ? AND deleted_flag = 0;
```

### Suggested Update
Ensure that NULL checks are explicitly handled if they are being used in WHERE clauses.
```sql
SELECT * FROM drivers WHERE driver_no = ? AND deleted_flag IS NOT NULL AND deleted_flag = 0;
```

---

## 3. Working Time for Schedule Fetch

### Problem Description
The method `getWorkingTimeForScheduleFetch` may involve complex joins or subqueries that could be impacted by the new SQL modes.

### Mocked Example
```sql
SELECT * FROM working_times WHERE driver_no = ? AND work_start_time >= ? AND work_start_time < ? AND deleted_flag = 0;
```

### Suggested Update
Ensure that you are using explicit date comparisons and handling NULL values properly.
```sql
SELECT * FROM working_times WHERE driver_no = ? AND work_start_time >= ? AND work_start_time < ? AND deleted_flag IS NOT NULL AND deleted_flag = 0;
```

---

## 4. Count Old Working Time

### Problem Description
The `countOldWorkingTime` query may be affected by changes in aggregate functions or stricter conditions on NULL values.

### Mocked Example
```sql
SELECT COUNT(*) FROM working_times WHERE driver_no = ? AND work_start_time < ? AND deleted_flag = 0;
```

### Suggested Update
Make sure to handle NULL values explicitly.
```sql
SELECT COUNT(*) FROM working_times WHERE driver_no = ? AND work_start_time < ? AND deleted_flag IS NOT NULL AND deleted_flag = 0;
```

---

## 5. Date Formatting and Comparison

### Problem Description
The method using moment.js for date comparisons may not align with MySQL’s date handling in version 8.0.

### Mocked Example
```sql
SELECT * FROM working_times WHERE DATE(work_start_time) = DATE(?);
```

### Suggested Update
Use explicit date functions to avoid issues due to SQL modes.
```sql
SELECT * FROM working_times WHERE work_start_time >= ? AND work_start_time < DATE_ADD(?, INTERVAL 1 DAY);
```

---

## Conclusion

After upgrading to MySQL 8.0, it is crucial to review and update the SQL queries in the TypeScript code to ensure compatibility. The changes involve checking for reserved keywords, explicitly handling NULL values, and ensuring that date comparisons are correctly formatted. By following the suggested updates, the code should function as intended with the new database version. It is also advisable to run unit tests after making these changes to verify that the updates resolve the issues without introducing new bugs.