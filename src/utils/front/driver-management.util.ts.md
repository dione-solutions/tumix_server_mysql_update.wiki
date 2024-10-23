# Report on SQL Query Failures After MySQL Upgrade from 5.7 to 8.0

## Overview
After upgrading from MySQL version 5.7 to 8.0, several SQL queries in the TypeScript code have failed. This report identifies the problematic queries and provides guidance on how to update them to be compatible with the new version.

## Summary of Issues

### 1. Usage of `$` for Bind Variables
**Problem:** 
In the queries, the `$` symbol is used for bind variables (e.g., `$office_no`, `$filterLevel`). This syntax is not supported in MySQL 8.0. Instead, named parameters should be prefixed with `:`.

**Example:**
```sql
SELECT 
  setting_value
FROM
  office_service_option
WHERE
  service_option_no = 6
AND
  setting_key = 'DRIVER_NUMBER'             
AND
  office_no = $office_no
AND
  deletedAt IS NULL
```

**Updated Query:**
```sql
SELECT 
  setting_value
FROM
  office_service_option
WHERE
  service_option_no = 6
AND
  setting_key = 'DRIVER_NUMBER'             
AND
  office_no = :office_no
AND
  deletedAt IS NULL
```

### 2. Use of `IFNULL`
**Problem:**
The use of `IFNULL` is generally acceptable, but if there are compatibility issues with NULL handling in MySQL 8.0, consider using `COALESCE`, which is more standard SQL.

**Example:**
```sql
IFNULL(d.sei_kana, '') as driver_sei_kana
```

**Updated Query:**
```sql
COALESCE(d.sei_kana, '') as driver_sei_kana
```

### 3. Use of `ELT` and `FIELD`
**Problem:**
The use of `ELT` and `FIELD` functions in the `UPDATE` statement may need to be reviewed to ensure compatibility. If they cause issues, consider using a CASE statement instead.

**Example:**
```sql
UPDATE driver
SET 
  sei = ELT(FIELD(driver_no, :driverNos), :seis)
```

**Updated Query:**
```sql
UPDATE driver
SET 
  sei = CASE 
    WHEN driver_no = :driverNos[0] THEN :seis[0]
    WHEN driver_no = :driverNos[1] THEN :seis[1]
    ...
  END
```

### 4. Handling of `GROUP BY`
**Problem:**
MySQL 8.0 has stricter rules regarding `GROUP BY`. Ensure that all selected columns are either aggregated or included in the `GROUP BY` clause.

**Example:**
```sql
GROUP BY dr.driver_result_no, dr.driver_no
```

**Updated Query:**
Make sure all selected columns are either aggregated or part of the `GROUP BY`. Review and adjust accordingly.

### 5. Use of `HAVING` Clause
**Problem:**
The `HAVING` clause should be verified to ensure it does not reference non-aggregated columns unless they are part of the `GROUP BY`.

**Example:**
```sql
HAVING dr.start_datetime = (
  SELECT MAX(start_datetime) FROM driver_result WHERE driver_no = dr.driver_no
)
```

**Updated Query:**
Consider using a CTE (Common Table Expression) or a subquery to ensure clarity and adherence to SQL standards.

### 6. Deprecation of Certain Functions
**Problem:**
Some functions might have been deprecated in MySQL 8.0. Review the MySQL 8.0 documentation for any functions used in the queries.

**Example:**
You may need to replace certain functions with their recommended alternatives.

**Updated Query:**
Refer to the MySQL documentation for the appropriate replacements.

## Conclusion
The upgrade from MySQL 5.7 to 8.0 has introduced several compatibility issues in the SQL queries within the TypeScript code. Each identified issue requires specific changes to the SQL syntax or logic to conform to the new standards and behaviors of MySQL 8.0. It is crucial to thoroughly test each updated query to ensure that it behaves as expected in the new environment.