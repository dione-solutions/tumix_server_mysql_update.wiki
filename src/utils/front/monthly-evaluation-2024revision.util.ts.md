# SQL Query Update Report for Migration from MySQL 5.7 to 8.0

## Overview

The TypeScript code provided interacts with a MySQL database using Sequelize. Following the upgrade from MySQL version 5.7 to version 8.0, certain SQL queries may encounter issues due to deprecated features, changes in behavior, or stricter SQL standards.

### Identified Issues

1. **Use of `IFNULL()` and `NULL` Handling:**
   - In MySQL 8.0, `IFNULL()` could potentially yield unexpected behavior if the underlying data type has changed or if NULL handling has become stricter.
   - **Example Issue:**
     ```sql
     IFNULL(TRUNCATE(TIME_TO_SEC(is2.binding_time) / 60, 0), 0)
     ```
   - **Update Suggestion:**
     Replace `IFNULL()` with `COALESCE()` for better compatibility and clarity. 
     ```sql
     COALESCE(TRUNCATE(TIME_TO_SEC(is2.binding_time) / 60, 0), 0)
     ```

2. **Use of `TRUNCATE` in Aggregate Functions:**
   - The behavior of `TRUNCATE` in aggregate functions may have changed.
   - **Example Issue:**
     ```sql
     TRUNCATE(TIME_TO_SEC(CASE WHEN is2.preweek_handle_time IS NOT NULL THEN is2.preweek_handle_time ELSE 0 END) / 2, 0)
     ```
   - **Update Suggestion:**
     Ensure that the division and truncation logic is preserved. It might be useful to explicitly cast types to avoid unexpected behavior.
     ```sql
     TRUNCATE(CASE WHEN is2.preweek_handle_time IS NOT NULL THEN TIME_TO_SEC(is2.preweek_handle_time) ELSE 0 END / 2, 0)
     ```

3. **Handling of `GROUP BY` and `ORDER BY`:**
   - MySQL 8.0 enforces stricter rules regarding the use of columns in `ORDER BY` and `GROUP BY` clauses, especially when not all selected columns are aggregated.
   - **Example Issue:**
     ```sql
     GROUP BY driver_no
     ORDER BY driver_month, driver_deletedAt IS NOT NULL, ...
     ```
   - **Update Suggestion:**
     Ensure all columns in the `SELECT` clause are either aggregated or included in the `GROUP BY` clause.
     ```sql
     GROUP BY driver_no, driver_month, driver_deletedAt, ...
     ```

4. **Use of `TIME_FORMAT()` and `SEC_TO_TIME()`:**
   - The functions may not be affected directly, but ensure that they are being used correctly with valid inputs.
   - **Example Issue:**
     ```sql
     TIME_FORMAT(SEC_TO_TIME(SUM(...)), '%H:%i')
     ```
   - **Update Suggestion:**
     Ensure input values are valid and consider using `FORMAT()` for consistent results.
     ```sql
     FORMAT(SEC_TO_TIME(SUM(...)), '%H:%i')
     ```

## Mocked Examples

### Example of Updated Query

**Original Query:**
```sql
SELECT
    d.driver_no AS driver_no,
    IFNULL(TRUNCATE(TIME_TO_SEC(is2.binding_time) / 60, 0), 0) AS total_binding_judge
FROM
    improvement_standards_2024revision is2
WHERE
    is2.office_no = :officeNo
GROUP BY
    driver_no
ORDER BY
    driving_date
```

**Updated Query:**
```sql
SELECT
    d.driver_no AS driver_no,
    COALESCE(TRUNCATE(TIME_TO_SEC(is2.binding_time) / 60, 0), 0) AS total_binding_judge
FROM
    improvement_standards_2024revision is2
WHERE
    is2.office_no = :officeNo
GROUP BY
    driver_no
ORDER BY
    driving_date
```

## Conclusion

The migration from MySQL 5.7 to 8.0 may require adjustments to SQL queries to ensure compatibility and to avoid deprecated behaviors. The above issues and their solutions should be reviewed and implemented in the TypeScript code to ensure smooth operation with the new database version.