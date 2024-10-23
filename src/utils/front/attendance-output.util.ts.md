# SQL Migration Report: Issues with TypeScript Code after MySQL Upgrade

## Overview

After upgrading from MySQL 5.7 to 8.0, various SQL queries in the TypeScript codebase are failing. The following report identifies the specific queries causing issues, explains the problems, and provides examples of how to update them to work with MySQL 8.0.

## Identified Issues

### 1. `sec_to_time` and `time_to_sec` Functions

**Problem**: The use of `SEC_TO_TIME` and `TIME_TO_SEC` functions directly in aggregations and calculations can lead to unexpected results or errors in MySQL 8.0.

**Example**:
```sql
SELECT SEC_TO_TIME(SUM(TIME_TO_SEC(TIME(drb.holiday_over_time)))) AS sum_holiday_over_time
```

**Solution**: Use `CAST` or `FORMAT` to ensure proper handling of time values. 

**Updated Query**:
```sql
SELECT SEC_TO_TIME(SUM(TIME_TO_SEC(drb.holiday_over_time))) AS sum_holiday_over_time
```

### 2. JSON Functions

**Problem**: The use of `JSON_EXTRACT` and `CAST` on JSON values might not behave as expected due to stricter validation in MySQL 8.0.

**Example**:
```sql
CASE WHEN JSON_EXTRACT(drb.general_additional_items, '$.general_purpose_number1') IS NOT NULL
    THEN CAST(JSON_EXTRACT(drb.general_additional_items, '$.general_purpose_number1') AS DECIMAL(15,3))
ELSE NULL END AS general_purpose_number1
```

**Solution**: Ensure that the JSON structure is valid and properly indexed. Use `JSON_UNQUOTE` to handle string values.

**Updated Query**:
```sql
CASE WHEN JSON_UNQUOTE(JSON_EXTRACT(drb.general_additional_items, '$.general_purpose_number1')) IS NOT NULL
    THEN CAST(JSON_UNQUOTE(JSON_EXTRACT(drb.general_additional_items, '$.general_purpose_number1')) AS DECIMAL(15,3))
ELSE NULL END AS general_purpose_number1
```

### 3. Date Functions

**Problem**: The use of `DATE_FORMAT` and other date functions may yield unexpected results due to changes in date handling in MySQL 8.0.

**Example**:
```sql
date_format(drb.start_datetime,'%Y/%m')
```

**Solution**: Ensure the date is properly formatted and consider using `STR_TO_DATE` if necessary.

**Updated Query**:
```sql
DATE_FORMAT(drb.start_datetime, '%Y/%m') AS formatted_start_date
```

### 4. Use of `IFNULL` and `NULL` Checks

**Problem**: The use of `IFNULL` or direct null checks in certain contexts may lead to performance issues or unexpected results.

**Example**:
```sql
IFNULL(sub.holiday_work_count, 0)
```

**Solution**: Use `COALESCE` as it is more efficient and provides better readability.

**Updated Query**:
```sql
COALESCE(sub.holiday_work_count, 0) AS holiday_work_count
```

### 5. `GROUP BY` and `HAVING` Clauses

**Problem**: MySQL 8.0 enforces stricter rules for `GROUP BY` and `HAVING` clauses. All selected fields must be either aggregated or included in the `GROUP BY` clause.

**Example**:
```sql
GROUP BY driving_month, driver_name, driver_no
HAVING data_check IS NOT NULL
```

**Solution**: Ensure all selected fields in the query are either aggregated or included in the `GROUP BY` clause.

**Updated Query**:
```sql
GROUP BY driving_month, driver_name, driver_no, data_check
HAVING data_check IS NOT NULL
```

## Conclusion

The above examples highlight common issues encountered when migrating SQL queries from MySQL 5.7 to 8.0. Each identified problem includes a proposed solution with updated query examples. It is crucial to review all SQL queries for compliance with MySQL 8.0 standards to ensure the application functions as expected post-migration.