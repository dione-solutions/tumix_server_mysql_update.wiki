# Report on SQL Query Failures Due to Database Upgrade from MySQL 5.7 to 8.0

## Overview

After upgrading from MySQL 5.7 to 8.0, several SQL queries in the provided TypeScript code are likely to fail due to changes in SQL syntax, reserved keywords, and handling of certain data types. Below are the identified issues and suggested fixes for each query.

### 1. Handling of `deletedAt` Column

#### Problem
In MySQL 8.0, the handling of `NULL` values and the use of `IS NULL` or `IS NOT NULL` in queries might need to be revisited, especially with regard to how the `deletedAt` column is used.

#### Example
```sql
AND driver.deletedAt IS NULL
```

#### Solution
Ensure that the `deletedAt` column is indexed correctly or consider using a different flag for soft deletes to avoid ambiguity with NULL values.

### 2. Use of `NOW()`

#### Problem
The use of `NOW()` in the `UPDATE` statement could be problematic if there are timezone discrepancies.

#### Example
```sql
updatedAt = NOW()
```

#### Solution
Use `CURRENT_TIMESTAMP` instead, which is more explicit regarding the time zone and may be more compatible with newer versions.

#### Updated Code
```ts
updatedAt = CURRENT_TIMESTAMP
```

### 3. SQL Mode Changes

#### Problem
MySQL 8.0 has stricter SQL modes by default, which can affect how certain queries are executed. For instance, using a column alias without the `AS` keyword can lead to errors.

#### Example
```sql
driver.deletedAt driver_deletedAt
```

#### Solution
Explicitly use the `AS` keyword for clarity.

#### Updated Code
```sql
driver.deletedAt AS driver_deletedAt
```

### 4. Use of `DATE_FORMAT`

#### Problem
`DATE_FORMAT` syntax may still work, but its usage can lead to confusion if not carefully checked against the new SQL modes.

#### Example
```sql
DATE_FORMAT(operations_schedule_labor_regulations.start_time, '%H:%i') start_time
```

#### Solution
Ensure that the input data types are correct and consider using a more explicit formatting method if necessary.

#### Updated Code
```sql
DATE_FORMAT(operations_schedule_labor_regulations.start_time, '%H:%i') AS start_time
```

### 5. Replacements with Arrays

#### Problem
Using `IN (:driver_nos)` with an array may not work as expected if the array is empty or not correctly passed.

#### Example
```sql
AND driver.driver_no IN (:driver_nos)
```

#### Solution
Check if `driverNos` is an empty array before constructing the SQL query. If it is empty, exclude this condition or handle it appropriately to prevent SQL errors.

#### Updated Code
```ts
${driverNos?.length > 0 ? 'AND driver.driver_no IN (:driver_nos)' : ''}
```

### Summary of Changes

- Ensure proper handling of `NULL` values in the `deletedAt` column.
- Replace `NOW()` with `CURRENT_TIMESTAMP`.
- Use the `AS` keyword for all column aliases.
- Confirm that all date formatting functions are correctly used.
- Validate that array replacements for `IN` clauses are handled correctly.

### Mocked Example

Below is a mocked example of how one of the queries should be updated:

#### Original Query
```sql
UPDATE
    operations_schedule
SET
    holiday_type = :holiday_type,
    start_time = :start_time,
    end_time = :end_time,
    updated_user_no = :user_no,
    updatedAt = NOW()
WHERE
    office_no = :office_no
    AND work_date = :work_date
    AND driver_no = :driver_no
```

#### Updated Query
```sql
UPDATE
    operations_schedule
SET
    holiday_type = :holiday_type,
    start_time = :start_time,
    end_time = :end_time,
    updated_user_no = :user_no,
    updatedAt = CURRENT_TIMESTAMP
WHERE
    office_no = :office_no
    AND work_date = :work_date
    AND driver_no = :driver_no
```

By implementing these changes, the SQL queries should work correctly with MySQL 8.0, resolving any compatibility issues that arise from the upgrade.