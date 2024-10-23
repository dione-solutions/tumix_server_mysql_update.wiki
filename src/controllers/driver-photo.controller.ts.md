# Report on SQL Query Failures Due to Database Upgrade from MySQL 5.7 to 8.0

## Overview

With the upgrade of the SQL database from version 5.7 to 8.0, some SQL queries in the TypeScript code have started failing. The issues primarily stem from stricter SQL modes, deprecations, and changes in default behaviors introduced in MySQL 8.0. This report identifies the failing queries and provides solutions to update them accordingly.

---

## Identified Issues and Solutions

### 1. `DriverDaoUtil.checkAccessToken(accessToken)`

#### Problem
The method `checkAccessToken` may be executing a query that is affected by the stricter SQL mode in MySQL 8.0. If the access token is not found, it may return `null`, which the subsequent code does not handle properly.

#### Suggested Update
Ensure that the query checks for both the existence of the access token and handles the case when no results are found.

#### Example Query Update
```sql
SELECT driver_no FROM drivers WHERE access_token = ? AND deleted_flag = 0 LIMIT 1;
```
**Explanation**: Ensure the query checks for `deleted_flag` and uses `LIMIT 1` to avoid issues with multiple results.

---

### 2. `DriverDaoUtil.getDrivingFileInfo(...)`

#### Problem
This function retrieves driver file information but may be affected by MySQL's changes to how NULL and empty values are handled. If the query returns null or an unexpected format, it may cause errors in the subsequent processing.

#### Suggested Update
Handle cases where the query returns no results more gracefully.

#### Example Query Update
```sql
SELECT * FROM driver_file_info WHERE driver_no = ? AND cargo_load_place_no = ? AND driver_file_type = ? AND deleted_flag = 0;
```
**Explanation**: Ensure that the `deleted_flag` is checked, and handle scenarios where no records are returned.

---

### 3. `DriverDaoUtil.createDriverFileInfo(...)`

#### Problem
Inserting data into the `driver_file_info` table may fail if there are constraints that are not being properly managed, especially related to `NOT NULL` fields.

#### Suggested Update
Check that all required fields are being provided and are not null.

#### Example Insert Update
```sql
INSERT INTO driver_file_info (cargo_load_place_no, driver_file_type, created_driver_no, updated_driver_no) VALUES (?, ?, ?, ?);
```
**Explanation**: Ensure all required fields are included and validate inputs before executing the query.

---

### 4. `DriverDaoUtil.updateDrivingFileInfo(...)`

#### Problem
The update operation may face issues if any of the fields being updated are marked as `NOT NULL` and are being passed as null.

#### Suggested Update
Validate all fields before updating.

#### Example Update Query
```sql
UPDATE driver_file_info SET file_ext = ?, file_address = ?, updated_driver_no = ? WHERE driver_file_no = ?;
```
**Explanation**: Ensure that `file_ext` and `file_address` are not null before executing the update.

---

### 5. `DriverDaoUtil.deleteDrivingFileInfo(...)`

#### Problem
Deleting records may fail if there are foreign key constraints not being considered, especially with the new default settings in MySQL 8.0.

#### Suggested Update
Ensure that any foreign key constraints are handled, possibly by using cascading deletes or by modifying the foreign key settings.

#### Example Delete Query
```sql
DELETE FROM driver_file_info WHERE driver_file_no = ? AND deleted_flag = 0;
```
**Explanation**: Use a soft delete approach by checking `deleted_flag` instead of directly deleting records.

---

## Conclusion

The migration from MySQL 5.7 to 8.0 has introduced several changes that require updates to SQL queries in the provided TypeScript code. The suggested updates focus on ensuring compliance with stricter SQL modes, handling NULL values appropriately, and managing foreign key constraints effectively.

By implementing the proposed changes, the code should function correctly with the latest version of MySQL. It is advisable to thoroughly test each updated query to ensure expected behavior in the application.