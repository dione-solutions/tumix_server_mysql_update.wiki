# Report on SQL Query Failures after Upgrade to MySQL 8.0

## Overview
After upgrading the SQL database from version 5.7 to 8.0, several SQL queries in the TypeScript code have begun to fail. The following report details the specific queries that are failing, the reasons for their failure, and the recommended updates to make them compatible with MySQL 8.0.

---

## Issues Identified

### 1. Query using ELT and FIELD in `bulkUpdateVariableWork`

#### Problem
The `bulkUpdateVariableWork` method uses the `ELT` and `FIELD` functions in a way that is not compatible with the new SQL mode defaults in MySQL 8.0. These functions may not behave as expected when used in an update context with multiple records.

#### Current SQL
```sql
update drive_rec_base
set
    variable_scheduled_over_time = ELT( FIELD( driving_no, :driving_nos ), :variable_scheduled_over_times ),
    variable_unscheduled_over_time = ELT( FIELD( driving_no, :driving_nos ), :variable_unscheduled_over_times ),
    variable_additional_over_time_flag = ELT( FIELD( driving_no, :driving_nos ), :variable_additional_over_time_flags ),
    updated_user_no = :updated_user_no,
    updatedAt = now()
where
    driving_no in( :driving_nos )
```

#### Recommended Update
Instead of using `ELT` and `FIELD`, consider using a `CASE` statement for clarity and compatibility. This approach is less prone to issues with SQL mode changes.

#### Updated SQL
```sql
update drive_rec_base
set
    variable_scheduled_over_time = CASE
        WHEN driving_no = :driving_no1 THEN :variable_scheduled_over_time1
        WHEN driving_no = :driving_no2 THEN :variable_scheduled_over_time2
        -- Add more cases as needed
    END,
    variable_unscheduled_over_time = CASE
        WHEN driving_no = :driving_no1 THEN :variable_unscheduled_over_time1
        WHEN driving_no = :driving_no2 THEN :variable_unscheduled_over_time2
        -- Add more cases as needed
    END,
    variable_additional_over_time_flag = CASE
        WHEN driving_no = :driving_no1 THEN :variable_additional_over_time_flag1
        WHEN driving_no = :driving_no2 THEN :variable_additional_over_time_flag2
        -- Add more cases as needed
    END,
    updated_user_no = :updated_user_no,
    updatedAt = now()
where
    driving_no in (:driving_no1, :driving_no2 /*, more driving_nos */)
```

### 2. JSON Data Handling
MySQL 8.0 introduces stricter handling of JSON data types. Some queries may be attempting to manipulate JSON data without proper type checks.

#### Current SQL Example
```sql
where json_column = :json_value
```

#### Recommended Update
Ensure that any JSON data comparisons are being done using the correct JSON functions provided by MySQL 8.0, such as `JSON_UNQUOTE` or `JSON_EXTRACT`.

#### Updated SQL
```sql
where JSON_UNQUOTE(json_column) = :json_value
```

### 3. Default SQL Modes
MySQL 8.0 has a default SQL mode that includes `STRICT_TRANS_TABLES` and `NO_ZERO_DATE`, which may cause queries to fail if they are trying to insert or update with invalid dates.

#### Recommended Action
Review queries that insert or update date fields to ensure they handle invalid dates appropriately. Add checks or defaults to avoid issues with these stricter modes.

#### Updated SQL Example
```sql
SET @valid_date = IF(:input_date IS NOT NULL, :input_date, NOW());
INSERT INTO my_table (date_column) VALUES (@valid_date);
```

---

## Conclusion
The transition from MySQL 5.7 to 8.0 introduces several changes that can cause existing queries to fail. The main issues revolve around the use of functions like `ELT` and `FIELD`, stricter JSON handling, and the introduction of new SQL modes that require more stringent data validation.

By updating the SQL queries as outlined in this report, the codebase will be better aligned with MySQL 8.0 standards, ensuring smoother operation and reducing the likelihood of runtime errors.