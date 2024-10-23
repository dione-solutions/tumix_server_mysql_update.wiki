# SQL Query Compatibility Report for MySQL Upgrade from 5.7 to 8.0

This report identifies potential issues in the provided TypeScript code due to the upgrade of MySQL from version 5.7 to 8.0. It outlines the failing SQL queries, describes the problems, and provides mock examples of how to fix them.

## 1. Issues with `GROUP BY` and `ONLY_FULL_GROUP_BY`

### Problem Description:
In MySQL 8.0, the `ONLY_FULL_GROUP_BY` SQL mode is enabled by default. This mode requires that all columns in the `SELECT` clause that are not aggregated must be included in the `GROUP BY` clause. The current code may produce errors if it does not comply with this requirement.

### Failing Queries:
- **getDistanceInfo**
- **getFuelEconomyInfo**
- **getOverTimeInfo**
- **getOverTimeAverage**

### Example of Failing Query:
```sql
SELECT
    driver.driver_no,
    driver.sei,
    driver.mei,
    driver.deletedAt
FROM
    driver 
LEFT JOIN drive_rec_base
    ON drive_rec_base.office_no = driver.office_no
WHERE
    driver.office_no = :office_no
GROUP BY
    driver.driver_no
```

### Solution:
Update the `GROUP BY` clauses to include all non-aggregated columns or use the aggregation function properly.

#### Updated Example:
```sql
GROUP BY
    driver.driver_no,
    driver.sei,
    driver.mei,
    driver.deletedAt
```

## 2. Use of `IFNULL` and `NULL` Handling

### Problem Description:
The behavior of `IFNULL` and other null handling functions may yield different results in MySQL 8.0. It's essential to ensure that the queries handle null values correctly and consistently.

### Failing Queries:
- **getFuelEconomyInfo**
- **getOverTimeAverage**

### Example of Failing Query:
```sql
IFNULL(TBL1.travelled_distance, 0) AS travelled_distance
```

### Solution:
Use the `COALESCE` function, which is ANSI SQL compliant, to ensure compatibility.

#### Updated Example:
```sql
COALESCE(TBL1.travelled_distance, 0) AS travelled_distance
```

## 3. Changes in String Functions

### Problem Description:
MySQL 8.0 introduced changes in string functions and their behavior. Functions like `TIME` and `SEC_TO_TIME` may require adjustments.

### Failing Queries:
- **getOverTimeInfo**
- **getOverTimeAverage**

### Example of Failing Query:
```sql
CAST (time_format(sec_to_time(sum(time_to_sec(time(drb.unscheduled_over_time))), '%H') AS SIGNED)
```

### Solution:
Ensure that the string handling functions are used correctly, and verify the expected output.

#### Updated Example:
```sql
CAST (TIME_FORMAT(SEC_TO_TIME(SUM(TIME_TO_SEC(drb.unscheduled_over_time))), '%H') AS SIGNED)
```

## 4. `IN` Clause with NULL Values

### Problem Description:
The behavior of `IN` clauses with NULL values may differ in MySQL 8.0. Queries that utilize the `IN` clause should be checked for potential issues when NULLs are present.

### Failing Queries:
- **getOverTimeInfo**
- **getOverTimeAverage**

### Example of Failing Query:
```sql
AND d.labor_regulations_no IN (:labor_regulations)
```

### Solution:
Ensure that the queries handle NULL values correctly, potentially using `IS NULL` checks or filtering out NULLs from the list.

#### Updated Example:
```sql
AND (d.labor_regulations_no IN (:labor_regulations) OR :labor_regulations IS NULL)
```

## 5. Deprecation of Certain Syntax

### Problem Description:
Some SQL syntax that was allowed in previous versions may be deprecated in MySQL 8.0. Check for deprecated functions or syntax in the queries.

### Failing Queries:
- All queries should be reviewed for deprecated syntax.

### Solution:
Review the documentation for MySQL 8.0 and update any deprecated syntax to the recommended alternatives.

## Conclusion

The upgrade from MySQL 5.7 to 8.0 introduces several changes that could affect the execution of SQL queries in the provided TypeScript code. The main areas of concern are related to `GROUP BY` rules, NULL handling, string functions, and deprecated syntax. Each query should be reviewed and updated as per the recommendations in this report to ensure compatibility with MySQL 8.0.