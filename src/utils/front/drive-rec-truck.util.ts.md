# Report on SQL Queries Failing After Upgrade from MySQL 5.7 to 8.0

## Overview
After upgrading from MySQL 5.7 to 8.0, certain SQL queries in the provided TypeScript code have begun to fail. This report identifies these queries, describes the issues, and provides solutions to modify them for compatibility with the new database version.

## Identified Issues

### 1. Use of `$` for Bind Parameters
**Affected Queries:**
- `selectTruckSeq`
- `select`
- `getSelectSeq`
- `selectTruckNumbers`

**Problem:**  
In MySQL 8.0, the use of `$` for bind parameters in raw SQL queries is no longer supported. Instead, named parameters using `:` or positional parameters using `?` should be used.

**Example of Original Code:**
```sql
where 
    office_no = $office_no
    and driving_date = $driving_date
    and driver_no = $driver_no
```

**Updated Code:**
```sql
where 
    office_no = :office_no
    and driving_date = :driving_date
    and driver_no = :driver_no
```

### 2. `GROUP_CONCAT` Separator
**Affected Query:**
- `selectTruckByDrivingInfo`

**Problem:**  
In MySQL 8.0, the default `GROUP_CONCAT` separator is a comma. If a custom separator is required, it must be explicitly defined using the `SEPARATOR` clause.

**Example of Original Code:**
```sql
GROUP_CONCAT(CONCAT(...)) as truck_number
```

**Updated Code:**
```sql
GROUP_CONCAT(CONCAT(...) SEPARATOR '/') as truck_number
```

### 3. Handling of `deletedAt` Field
**Affected Queries:**
- `selectTruckNumbers`

**Problem:**  
In MySQL 8.0, the handling of soft deletes using fields like `deletedAt` may require changes to ensure compatibility with the new SQL mode settings (like `STRICT_TRANS_TABLES`). 

**Example of Original Code:**
```sql
where 
    trk.office_no = $office_no
order by 
    trk.deletedAt, trk.truck_number_1, trk.truck_number_2
```

**Updated Code:**
```sql
where 
    trk.office_no = :office_no
order by 
    trk.deletedAt IS NOT NULL, trk.truck_number_1, trk.truck_number_2
```

### 4. Handling of `NULL` Values in Aggregation
**Affected Query:**
- `selectMilageDaily`

**Problem:**  
In MySQL 8.0, the behavior of aggregate functions might differ when dealing with `NULL` values. Ensure that the logic for handling `NULL` values in the `SUM` function is explicitly defined.

**Example of Original Code:**
```sql
[sequelize.fn('sum', sequelize.col('milage')), 'milage']
```

**Updated Code:**
```sql
[sequelize.fn('SUM', sequelize.fn('IFNULL', sequelize.col('milage'), 0)), 'milage']
```

## Conclusion
The transition from MySQL 5.7 to 8.0 necessitates changes in the SQL queries due to changes in parameter binding, default behaviors of aggregate functions, and stricter handling of `NULL` values. The above modifications should ensure that the SQL queries function correctly in the new database environment. Each query should be tested after making these adjustments to confirm that they return the expected results.