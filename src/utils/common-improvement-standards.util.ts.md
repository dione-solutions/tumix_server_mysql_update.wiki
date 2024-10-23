# Report on SQL Query Failures After MySQL Upgrade from 5.7 to 8.0

## Overview
After upgrading the SQL database from version 5.7 to 8.0, several queries in the TypeScript code within `common-improvement-standards.util.ts` have begun to fail. This report identifies the problematic queries, outlines the issues, and provides suggested modifications to ensure compatibility with MySQL 8.0.

## Identified Issues

### 1. Use of `ELT` with `FIELD`
**Problem:**
The queries using `ELT` and `FIELD` functions may not behave as expected due to changes in how MySQL handles NULLs and types in expressions.

**Example:**
```sql
UPDATE improvement_standards
SET binding_time = ELT(FIELD(improvement_standards_no, :improvementStandardsNos), :bindingTime)
WHERE improvement_standards_no in (:improvementStandardsNos)
```

**Solution:**
Instead of using `ELT` and `FIELD`, consider using a more straightforward `CASE` statement to handle the conditions. 

**Updated Query:**
```sql
UPDATE improvement_standards
SET binding_time = CASE 
    WHEN improvement_standards_no = :improvementStandardsNo1 THEN :bindingTime1
    WHEN improvement_standards_no = :improvementStandardsNo2 THEN :bindingTime2
    -- Add additional conditions as necessary
END
WHERE improvement_standards_no IN (:improvementStandardsNos)
```

### 2. Changes in `TIMESTAMPDIFF` Behavior
**Problem:**
The `TIMESTAMPDIFF` function may require explicit handling of date formats to ensure consistent results across versions.

**Example:**
```sql
SELECT TIMESTAMPDIFF(MINUTE, rest_start_datetime, rest_end_datetime) AS rest_time
```

**Solution:**
Ensure that the date formats being passed into `TIMESTAMPDIFF` are compatible with MySQL 8.0. You might need to cast the dates explicitly.

**Updated Query:**
```sql
SELECT TIMESTAMPDIFF(MINUTE, CAST(rest_start_datetime AS DATETIME), CAST(rest_end_datetime AS DATETIME)) AS rest_time
```

### 3. Issues with `GROUP BY` and Non-Aggregated Columns
**Problem:**
MySQL 8.0 enforces stricter SQL mode settings which may cause queries with `GROUP BY` clauses to fail if they contain non-aggregated columns that are not included in the `GROUP BY` clause.

**Example:**
```sql
GROUP BY office_no, driving_date, driver_no
```

**Solution:**
Make sure all selected columns in the `SELECT` statement are either aggregated or included in the `GROUP BY` clause.

**Updated Query:**
```sql
SELECT office_no, driving_date, driver_no, SUM(rest_time) AS total_rest_time
FROM your_table
GROUP BY office_no, driving_date, driver_no
```

### 4. Use of `FOR UPDATE` with `SELECT`
**Problem:**
The behavior of `SELECT ... FOR UPDATE` may have been affected by changes in locking behavior in MySQL 8.0.

**Example:**
```sql
SELECT * FROM improvement_standards WHERE office_no = :officeNo FOR UPDATE
```

**Solution:**
Ensure that the transaction isolation level is set appropriately, and consider checking the consistency of the locking mechanism.

**Updated Query:**
```sql
SELECT * FROM improvement_standards WHERE office_no = :officeNo LOCK IN SHARE MODE
```

## Conclusion
The upgrade from MySQL 5.7 to 8.0 has introduced several changes that may affect the behavior of existing SQL queries within the TypeScript code. The outlined problems and proposed solutions should help in updating the queries to ensure compatibility with the new database version.

### Next Steps
1. Implement the suggested modifications to the identified queries.
2. Test the updated queries in a development environment to confirm functionality.
3. Review any additional queries that may not have been covered in this report for similar issues.