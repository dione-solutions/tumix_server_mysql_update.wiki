# Report on SQL Query Failures After MySQL Upgrade from 5.7 to 8.0

After upgrading the MySQL database from version 5.7 to version 8.0, certain SQL queries in the provided TypeScript code are failing. Below is an analysis of the problematic queries, the issues causing failures, and how to fix them.

## 1. Problematic Queries Overview

### 1.1. Use of `$` for Bind Variables

The code uses `$` to define bind variables in SQL queries, which is not supported in MySQL 8.0. Instead, it should use `:variable_name` syntax.

#### Example of Failing Query
```sql
where office_no = $officeNo
```

#### Updated Query
```sql
where office_no = :officeNo
```

### 1.2. Use of `date_format`

The `date_format` function is still supported in MySQL 8.0, but if the underlying data types have changed or if the time zone settings have changed, it may lead to unexpected behavior or errors. Ensure the data types for time-related fields are correct.

#### Example of Failing Query
```sql
date_format( work_start_time, '%H:%i') work_start_time
```

#### Updated Query
```sql
date_format( work_start_time, '%H:%i') as work_start_time
```

### 1.3. Handling of NULL with `IFNULL`

MySQL 8.0 has stricter handling of NULLs in certain contexts. Ensure that any usage of `IFNULL` does not lead to unexpected results.

#### Example of Failing Query
```sql
order by concat(IFNULL(work_type, ''), IFNULL(shift_pattern, ''))
```

#### Updated Query
```sql
order by concat(coalesce(work_type, ''), coalesce(shift_pattern, ''))
```

## 2. Detailed Changes for Each Query

### 2.1. Update Query Bind Syntax

Change all occurrences of `$variable` to `:variable`:

- **Before**:
  ```sql
  where office_no = $officeNo
  ```

- **After**:
  ```sql
  where office_no = :officeNo
  ```

### 2.2. Ensure Correct Usage of Date Functions

Review all instances of `date_format` and ensure they are used correctly with the expected data types.

- **Before**:
  ```sql
  date_format( work_start_time, '%H:%i') work_start_time
  ```

- **After**:
  ```sql
  date_format( work_start_time, '%H:%i') as work_start_time
  ```

### 2.3. Replace `IFNULL` with `COALESCE`

Replace `IFNULL` with `COALESCE` for better compatibility with MySQL 8.0.

- **Before**:
  ```sql
  order by concat(IFNULL(work_type, ''), IFNULL(shift_pattern, ''))
  ```

- **After**:
  ```sql
  order by concat(coalesce(work_type, ''), coalesce(shift_pattern, ''))
  ```

## 3. Example of Updated Query

### Original Query
```ts
const sql = `
select
    labor_regulations_no,
    office_no,
    ...
from labor_regulations
where
    office_no = $officeNo
    and deletedAt IS NULL
order by concat( IFNULL( work_type, ''), IFNULL( shift_pattern, '') )
`;
```

### Updated Query
```ts
const sql = `
select
    labor_regulations_no,
    office_no,
    ...
from labor_regulations
where
    office_no = :officeNo
    and deletedAt IS NULL
order by concat( coalesce( work_type, ''), coalesce( shift_pattern, '') )
`;
```

## Conclusion

After upgrading to MySQL 8.0, the code requires updates to the SQL queries to ensure compatibility. The key areas to address include the syntax for bind variables, the handling of NULL values, and the use of date formatting functions. By implementing the changes outlined in this report, the SQL queries should function correctly with the new database version.