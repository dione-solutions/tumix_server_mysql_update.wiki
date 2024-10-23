# SQL Query Update Report for DriverPlaceController

## Overview
After upgrading the SQL database from version 5.7 to version 8.0, certain SQL queries in the provided TypeScript code have started failing. This report identifies the problematic queries, describes the issues, and provides solutions to ensure compatibility with the new database version.

### Common Issues with MySQL 8.0
1. **Changes in Default SQL Modes**: MySQL 8.0 has stricter SQL modes, including `ONLY_FULL_GROUP_BY`, which can affect queries that do not adhere to these new rules.
2. **Reserved Words**: Some keywords that were not reserved in previous versions may now be reserved in MySQL 8.0, potentially causing syntax errors.
3. **Data Type Changes**: The handling of certain data types may have changed, necessitating adjustments in queries or data handling logic.

## Identified Issues and Fixes

### 1. `DriverDaoUtil.getWorkingTimeByNo`
**Problem**: 
The query fetching working time information might fail if it uses `GROUP BY` without selecting all non-aggregated columns, which is now required in MySQL 8.0.

**Example**:
```sql
SELECT driver_no, COUNT(*) FROM working_time GROUP BY driver_no;
```

**Fix**:
Ensure that all selected columns are either aggregated or included in the `GROUP BY` clause.

**Updated Query**:
```sql
SELECT driver_no, COUNT(*), MAX(start_time) FROM working_time GROUP BY driver_no;
```

### 2. `DriverDaoUtil.getCargoManualInfo`
**Problem**: 
If this query includes any deprecated functions or reserved words that are now reserved in MySQL 8.0, it will fail.

**Example**:
```sql
SELECT cargo_no FROM cargo WHERE status = 'active';
```

**Fix**:
Check the use of reserved words and ensure compatibility with the new SQL syntax.

**Updated Query**:
If `status` is a reserved word, use backticks:
```sql
SELECT cargo_no FROM cargo WHERE `status` = 'active';
```

### 3. `DriverDaoUtil.getShippingContractBySalesCargoNo`
**Problem**: 
This query may involve joins that do not specify the required conditions due to stricter enforcement of `JOIN` conditions in MySQL 8.0.

**Example**:
```sql
SELECT a.*, b.* FROM table_a a, table_b b WHERE a.id = b.id;
```

**Fix**:
Use explicit `JOIN` syntax and ensure that all join conditions are clear and complete.

**Updated Query**:
```sql
SELECT a.*, b.* FROM table_a a JOIN table_b b ON a.id = b.id;
```

### 4. `DriverDaoUtil.getDriverComment`
**Problem**: 
If this function does any filtering or aggregation that doesn't respect the new SQL modes, it may fail.

**Example**:
```sql
SELECT * FROM driver_comments WHERE driver_id = ? GROUP BY comment;
```

**Fix**:
Add necessary aggregation or change the SQL mode settings (not recommended).

**Updated Query**:
```sql
SELECT driver_id, comment, COUNT(*) FROM driver_comments WHERE driver_id = ? GROUP BY driver_id, comment;
```

### 5. `DriverDaoUtil.getAgreementBySalesCargoNo`
**Problem**: 
Similar to other queries, if it uses any deprecated or reserved SQL syntax, it will fail.

**Example**:
```sql
SELECT * FROM agreements WHERE cargo_no = ?;
```

**Fix**:
Review and modify any potential reserved words.

**Updated Query**:
If `cargo_no` is a reserved word, use backticks:
```sql
SELECT * FROM agreements WHERE `cargo_no` = ?;
```

## Conclusion
The upgrade to MySQL 8.0 may require several adjustments to SQL queries within the DriverPlaceController class. The issues stem from stricter SQL modes, reserved words, and changes in data type handling. The provided examples and solutions should guide developers in updating the affected queries to ensure compatibility with the new database version. It is also advisable to review the entire codebase for similar issues, especially if any other SQL queries are present in the `DriverDaoUtil` methods.