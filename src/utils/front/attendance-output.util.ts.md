# SQL Query Migration Report: MySQL 5.7 to 8.0

## Overview
This report identifies potential issues in the SQL queries within the TypeScript code due to the upgrade from MySQL 5.7 to 8.0. It provides a detailed analysis of the failing queries, including a mocked example and how to update them to be compliant with the new database version.

### Key Changes in MySQL 8.0
1. **Default SQL Mode**: MySQL 8.0 has stricter SQL modes by default, which might cause queries that were previously valid to fail.
2. **Removal of Certain Functions**: Functions and behaviors that were deprecated in 5.7 may have been removed in 8.0.
3. **Changes in JSON Handling**: JSON functions have been updated and may behave differently.
4. **Reserved Keywords**: Some keywords that were not reserved in 5.7 may be reserved in 8.0.

## Failing Queries and Solutions

### 1. `IFNULL` and `IF`
#### Issue
The use of `IFNULL` and `IF` may not yield expected results due to changes in how NULL values are handled in MySQL 8.0.

#### Example
```sql
IFNULL(sub.rest_time, 0)
```

#### Update
Replace `IFNULL` with `COALESCE`, which is the ANSI SQL standard and is recommended for better compatibility.

```sql
COALESCE(sub.rest_time, 0)
```

### 2. `SEC_TO_TIME` and `TIME_FORMAT`
#### Issue
The `SEC_TO_TIME` function may cause issues when dealing with larger values that exceed the time range.

#### Example
```sql
SEC_TO_TIME(SUM(TIME_TO_SEC(drb.holiday_over_time)))
```

#### Update
Ensure that the values passed to `SEC_TO_TIME` are within the acceptable range or handle overflow cases explicitly.

```sql
CASE 
    WHEN SUM(TIME_TO_SEC(drb.holiday_over_time)) > 86400 THEN '23:59:59'
    ELSE SEC_TO_TIME(SUM(TIME_TO_SEC(drb.holiday_over_time)))
END
```

### 3. Use of `JSON_EXTRACT`
#### Issue
The usage of JSON functions may be affected by the changes in how JSON data is handled in MySQL 8.0.

#### Example
```sql
JSON_EXTRACT(drb.general_additional_items, '$.general_purpose_number1')
```

#### Update
Ensure that JSON paths are correctly formatted and consider using `->` operator for better readability.

```sql
drb.general_additional_items->'$.general_purpose_number1'
```

### 4. `GROUP BY` with Non-Aggregated Columns
#### Issue
MySQL 8.0 enforces that all columns in the `SELECT` list that are not aggregated must be included in the `GROUP BY` clause.

#### Example
```sql
SELECT driver_no, MAX(drb.holiday) as holiday
FROM drive_rec_base drb
GROUP BY driver_no
```

#### Update
Add all non-aggregated columns to the `GROUP BY` clause.

```sql
GROUP BY driver_no, drb.holiday
```

### 5. Use of `IF` with `CASE`
#### Issue
Using `IF` in `CASE` statements may lead to unexpected results.

#### Example
```sql
CASE 
    WHEN drb.holiday = 'SOME_CONDITION' THEN IF(some_condition, 'value', 'default')
END
```

#### Update
Use `CASE` consistently for all conditions.

```sql
CASE 
    WHEN drb.holiday = 'SOME_CONDITION' THEN 
        CASE 
            WHEN some_condition THEN 'value' 
            ELSE 'default' 
        END 
END
```

## Conclusion
The transition from MySQL 5.7 to 8.0 may cause several queries in the TypeScript code to fail due to stricter SQL modes and changes in function behavior. The recommendations provided should help in updating the failing queries to ensure compatibility with MySQL 8.0. Testing the updated queries in a staging environment is crucial before deploying to production.