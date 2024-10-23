# SQL Query Update Report for MySQL 8.0 Migration

## Overview
This report identifies SQL queries in the provided TypeScript code that may fail due to changes in MySQL version 8.0 after upgrading from version 5.7. The report outlines the problems with each failing query, provides a mocked example, and suggests updates to ensure compatibility with the new database version.

## Identified Issues and Suggested Fixes

### 1. `SELECT` with `IN` Clause
**Affected Query:** 
```sql
SELECT driving_no, driver_no, driving_date
FROM (
    SELECT driving_no, driver_no, driving_date, SUBSTRING_INDEX(ref_driving_id, '-', 1) AS ref_driving_id
    FROM drive_rec_place
    WHERE office_no = :officeNo
    AND driving_date BETWEEN :drivingDateFrom AND :drivingDateTo
) T1
WHERE T1.ref_driving_id IN (:ids)
```

**Problem:**
In MySQL 8.0, the use of `IN` with a variable that is an array (like `:ids`) may lead to issues unless properly formatted. 

**Mocked Example:**
If `refDrivingIds` is an array like `['id1', 'id2']`, the query might not work as expected.

**Suggested Update:**
Use the `FIND_IN_SET` function or expand the array manually in the SQL statement to ensure proper parsing.

**Updated Query:**
```sql
WHERE FIND_IN_SET(T1.ref_driving_id, :ids) > 0
```

### 2. `CASE` Statement with `CONCAT` and `DATE_FORMAT`
**Affected Query:**
```sql
WHEN ed.ref_info1 = 18 AND ed.ref_info2 = 1 THEN CONCAT(DATE_FORMAT(ed.ref_item012, '%Y/%m/%d'), ' ', SEC_TO_TIME(CONVERT(ed.ref_item014, SIGNED) * 60))
```

**Problem:**
MySQL 8.0 has stricter rules on data types and conversions, which may cause this line to fail if `ref_item014` is not properly cast.

**Mocked Example:**
If `ref_item014` is a string representing a number, the conversion may fail.

**Suggested Update:**
Ensure the conversion is explicit and handle potential errors.

**Updated Query:**
```sql
WHEN ed.ref_info1 = 18 AND ed.ref_info2 = 1 THEN CONCAT(DATE_FORMAT(ed.ref_item012, '%Y/%m/%d'), ' ', SEC_TO_TIME(CAST(ed.ref_item014 AS SIGNED) * 60))
```

### 3. `IFNULL` in `SELECT` Statement
**Affected Query:**
```sql
IFNULL(oslr.holiday_type, 0) AS holiday_type
```

**Problem:**
The handling of NULL values in MySQL 8.0 has been improved, and the behavior of `IFNULL` might differ.

**Mocked Example:**
If `oslr.holiday_type` is NULL, the expected output may not be generated.

**Suggested Update:**
Use `COALESCE` instead of `IFNULL` for better compatibility and readability.

**Updated Query:**
```sql
COALESCE(oslr.holiday_type, 0) AS holiday_type
```

### 4. `UPDATE` with `IN` Clause
**Affected Query:**
```sql
UPDATE drive_rec_base
SET stamp_start_digitacho_datetime = null
WHERE office_no = :officeNo
AND driving_no IN (:drivingNos)
```

**Problem:**
Similar to the earlier issue with the `IN` clause, this may fail if `drivingNos` is not formatted correctly.

**Mocked Example:**
If `drivingNos` is an array like `['no1', 'no2']`, the query might not work as intended.

**Suggested Update:**
Utilize a subquery or ensure that the array is expanded properly.

**Updated Query:**
```sql
AND driving_no IN (SELECT driving_no FROM (SELECT :drivingNos AS driving_no) AS temp)
```

### 5. `INSERT` Statement Handling
**Affected Query:**
```sql
INSERT INTO log_hr_general (...)
VALUES (...)
```

**Problem:**
If the structure of `log_hr_general` has changed (e.g., new NOT NULL constraints), the insert may fail.

**Mocked Example:**
Trying to insert a NULL value into a column that does not accept NULLs.

**Suggested Update:**
Ensure all fields are properly filled and handle NULL checks.

**Updated Query:**
```sql
VALUES (..., IFNULL(:value, default_value), ...)
```

## Conclusion
The transition from MySQL 5.7 to 8.0 may introduce several compatibility issues related to SQL syntax and data handling. The suggested updates in this report aim to address these issues and ensure the queries work as expected in the new environment. 

It is advisable to thoroughly test each query after making the suggested changes to confirm functionality and performance.