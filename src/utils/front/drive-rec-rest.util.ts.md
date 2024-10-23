# SQL Compatibility Update Report for MySQL 8.0

## Overview
The transition from MySQL 5.7 to MySQL 8.0 introduces several changes that may affect existing SQL queries. This report identifies specific queries in the provided TypeScript code that are likely to fail after the upgrade and provides recommendations for updating them.

### Failing Queries and Recommendations

1. **Use of `IFNULL` in `ORDER BY` Clauses**
   - **Affected Queries**: `select`, `selectHourly`
   - **Problem**: MySQL 8.0 enforces stricter rules regarding the use of `IFNULL` in `ORDER BY` clauses. If the columns are null, it may lead to unexpected results.
   - **Example**:
     ```sql
     ORDER BY IFNULL(rest_start_datetime, rest_end_datetime) IS NULL ASC, IFNULL(rest_start_datetime, rest_end_datetime) ASC
     ```
   - **Fix**: Use `COALESCE` instead of `IFNULL` to ensure compatibility.
   - **Updated SQL**:
     ```sql
     ORDER BY COALESCE(rest_start_datetime, rest_end_datetime) IS NULL ASC, COALESCE(rest_start_datetime, rest_end_datetime) ASC
     ```

2. **Use of `$` for Bind Parameters**
   - **Affected Queries**: `selectLastDriveRecRest`, `getSelectSeq`, `selectTruckNumbers`, `insertRestStartDatetime`, `updateRestEndDatetime`, and `updateTotalRestTime`
   - **Problem**: MySQL 8.0 does not support the use of `$` as a prefix for bind parameters. It expects named parameters to be prefixed with `:` instead.
   - **Example**:
     ```sql
     WHERE office_no = $office_no
     ```
   - **Fix**: Replace `$` with `:` for binding parameters.
   - **Updated SQL**:
     ```sql
     WHERE office_no = :office_no
     ```

3. **`GROUP BY` with Non-Aggregated Columns**
   - **Affected Queries**: `getRestTime`
   - **Problem**: MySQL 8.0 enforces the SQL standard that requires all columns in the `SELECT` clause to either be part of an aggregate function or included in the `GROUP BY` clause.
   - **Example**:
     ```sql
     GROUP BY driving_no
     ```
   - **Fix**: Ensure that all selected columns are either aggregated or included in the `GROUP BY` clause.
   - **Updated SQL**:
     ```sql
     GROUP BY drr.driving_no, drr.place_type
     ```

4. **Use of `ORDER BY` with Non-Indexed Columns**
   - **Affected Queries**: `select`, `selectHourly`, `selectLastDriveRecRest`
   - **Problem**: MySQL 8.0 may perform poorly if `ORDER BY` is used on columns that are not indexed.
   - **Example**:
     ```sql
     ORDER BY rest_start_datetime, rest_end_datetime
     ```
   - **Fix**: Ensure that `rest_start_datetime` and `rest_end_datetime` are indexed, or consider an alternative sorting strategy.
   - **Updated SQL**: No change to the SQL syntax; ensure proper indexing.

5. **`DELETE` Statement with `LIKE` and bind parameters**
   - **Affected Query**: `bulkDeleteRestTimeAutoData`
   - **Problem**: The `LIKE` clause combined with bind parameters may not work as expected due to stricter parsing in MySQL 8.0.
   - **Example**:
     ```sql
     AND ref_driving_id LIKE :patern
     ```
   - **Fix**: Ensure that the bind parameter is correctly formatted. Consider removing the `LIKE` clause if possible.
   - **Updated SQL**: Ensure that `:patern` is correctly provided in the replacements.

6. **Use of Non-Standard Functions**
   - **Affected Queries**: `getRestTime`
   - **Problem**: Functions like `SEC_TO_TIME` and `TIME_FORMAT` may behave differently in MySQL 8.0.
   - **Example**:
     ```sql
     TIME_FORMAT(SEC_TO_TIME(IFNULL(SUM(TIME_TO_SEC(drr.rest_hours)),0)),'%H:%i')
     ```
   - **Fix**: Test these functions in MySQL 8.0 to confirm they produce the expected output. If issues arise, consider alternatives.
   - **Updated SQL**: No immediate change, but validate function outputs.

### Conclusion
The transition to MySQL 8.0 requires careful review and modification of existing SQL queries to ensure compatibility. The changes outlined above should be implemented to avoid runtime errors and ensure the application continues to function as intended. Testing the updated queries in a staging environment before deployment to production is highly recommended.