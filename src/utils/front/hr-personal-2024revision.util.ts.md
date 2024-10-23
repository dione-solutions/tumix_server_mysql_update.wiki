# Report on SQL Queries Failing After Database Upgrade from MySQL 5.7 to 8.0

## Overview
After upgrading the SQL database from version 5.7 to version 8.0, certain SQL queries in the TypeScript code have started to fail. This report identifies the problematic SQL segments and provides recommendations for updating them to ensure compatibility with the new database version.

### Common Issues with MySQL 8.0
1. **Reserved Keywords**: New reserved keywords may conflict with existing identifiers.
2. **Default Character Set Changes**: The default character set has changed to `utf8mb4`, which may affect string comparisons.
3. **Changes in SQL Modes**: The default SQL modes may now include `ONLY_FULL_GROUP_BY`, which can affect aggregate queries.
4. **Strict SQL Mode**: This mode can affect the behavior of NULL values and type conversions.

## Identified Issues

### 1. Use of `IFNULL` and `TRUNCATE`
```sql
SEC_TO_TIME(IFNULL(TIME_TO_SEC(TIME(drb.work_time)), 0) - IFNULL(TIME_TO_SEC(TIME(ort.official_rest_time)), 0)) AS total_working_hours,
```
#### Problem
MySQL 8.0 may enforce stricter type checks, leading to potential failures when performing calculations on NULL or unexpected types.

#### Suggested Fix
Ensure that all variables used in calculations are explicitly checked for NULL values before performing operations.

**Updated Query Example:**
```sql
SEC_TO_TIME(COALESCE(TIME_TO_SEC(TIME(drb.work_time)), 0) - COALESCE(TIME_TO_SEC(TIME(ort.official_rest_time)), 0)) AS total_working_hours,
```

### 2. Use of `DATE_FORMAT` in WHERE Clause
```sql
AND date_format(cm.cal_date,'%Y%m') = :drivingMonth
```
#### Problem
The `DATE_FORMAT` function may behave differently under strict SQL modes, especially if the format does not match expected types.

#### Suggested Fix
Ensure that you are comparing compatible types or consider using the `DATE` type directly.

**Updated Query Example:**
```sql
AND DATE_FORMAT(cm.cal_date, '%Y%m') = DATE_FORMAT(:drivingMonth, '%Y%m')
```

### 3. Dynamic SQL with `IN` Clause
```sql
${0 < where.driverNumbers?.length ? 'AND d.driver_no IN(:driverNumbers)' : ''}
```
#### Problem
MySQL 8.0 requires that the values in the `IN` clause be properly formatted and that the values should not be empty.

#### Suggested Fix
Use a prepared statement or ensure that the array is not empty before constructing the query.

**Updated Query Example:**
```sql
AND d.driver_no IN (:driverNumbers) 
```
Ensure that `driverNumbers` is populated before executing the query.

### 4. Aggregate Functions with `GROUP BY`
```sql
GROUP BY T1.driving_no
```
#### Problem
The `ONLY_FULL_GROUP_BY` SQL mode can lead to errors if the `SELECT` clause contains columns that are not aggregated or included in the `GROUP BY` clause.

#### Suggested Fix
Make sure that all non-aggregated columns in the `SELECT` statement are included in the `GROUP BY` clause.

**Updated Query Example:**
```sql
GROUP BY T1.driving_no, T1.office_no, T1.work_time
```

### 5. Use of `TIME_FORMAT`
```sql
TIME_FORMAT(SEC_TO_TIME(IFNULL(SUM(TIME_TO_SEC(T1.official_rest_time)),0)),'%H:%i:00') AS official_rest_time,
```
#### Problem
The handling of time formats may differ in MySQL 8.0, leading to unexpected results or errors.

#### Suggested Fix
Ensure that the time formatting functions are used correctly, and consider checking the type and format of `official_rest_time`.

**Updated Query Example:**
```sql
TIME_FORMAT(SEC_TO_TIME(COALESCE(SUM(TIME_TO_SEC(T1.official_rest_time)), 0)), '%H:%i:00') AS official_rest_time,
```

## Conclusion
The SQL queries in the TypeScript code may experience failures due to stricter type handling, reserved keywords, and changes in SQL modes in MySQL 8.0. By implementing the suggested updates, the queries can be made compatible with the new database version, ensuring smooth operation of the application. It is recommended to thoroughly test each updated query to validate functionality and performance.