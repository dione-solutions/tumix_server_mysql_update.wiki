# Report on SQL Query Failures and Fixes

## Overview
The code provided interacts with a MySQL database using Sequelize and has encountered issues due to the upgrade from MySQL 5.7 to MySQL 8.0. This report identifies the failing SQL queries and provides examples of how to modify them to be compatible with the new database version.

## Identified Issues and Fixes

### 1. **Use of `$` for Binding Variables**
**Problem:** The queries use `$variable_name` for binding variables. In MySQL 8.0, the use of named parameters with `$` is not supported. Instead, you should use `:variable_name`.

**Example:**
```sql
-- Original
where office_no = $office_no

-- Updated
where office_no = :office_no
```

### 2. **Usage of `IFNULL` Function**
**Problem:** The `IFNULL` function is still supported, but it is recommended to use `COALESCE` for better compatibility and performance.

**Example:**
```sql
-- Original
order by ifnull(arriving_time,start_time)

-- Updated
order by COALESCE(arriving_time, start_time)
```

### 3. **`DATE_FORMAT` in SELECT Statements**
**Problem:** While `DATE_FORMAT` is supported, it is recommended to use the `FORMAT` function for formatting dates in some contexts. 

**Example:**
```sql
-- Original
DATE_FORMAT(drb.start_datetime , '%Y/%m/%d %H:%i')

-- Updated
FORMAT(drb.start_datetime, 'yyyy/MM/dd HH:mm')
```

### 4. **Use of `ELT` and `FIELD`**
**Problem:** The use of `ELT` and `FIELD` functions in the `UPDATE` statements may cause issues if the data types are not compatible. Ensure that the types are consistent.

**Example:**
```sql
-- Original
office_no = ELT(FIELD(drive_rec_place_no, :driveRecPlaceNos), :officeNos)

-- Updated
office_no = CASE 
    WHEN drive_rec_place_no = :driveRecPlaceNos[1] THEN :officeNos[1]
    WHEN drive_rec_place_no = :driveRecPlaceNos[2] THEN :officeNos[2]
    -- Add more conditions as necessary
END
```

### 5. **Handling of NULL Values**
**Problem:** MySQL 8.0 has stricter checks on NULL values. Ensure that all comparisons handle NULL explicitly.

**Example:**
```sql
-- Original
AND deletedAt IS NULL

-- Updated
AND deletedAt IS NULL OR deletedAt = '0000-00-00 00:00:00'
```

### 6. **Use of `NOW()` and `CURRENT_TIMESTAMP`**
**Problem:** The function `NOW()` should be replaced with `CURRENT_TIMESTAMP` for better clarity and compatibility.

**Example:**
```sql
-- Original
updatedAt = NOW()

-- Updated
updatedAt = CURRENT_TIMESTAMP
```

### 7. **Transaction Management**
**Problem:** Ensure that the transaction management is consistent and that all queries that require a transaction are properly encapsulated.

**Example:**
```ts
// Original
sequelize.query(sql, {
    transaction: tran
});

// Updated
await sequelize.transaction(async (t) => {
    await sequelize.query(sql, { transaction: t });
});
```

## Summary of Changes
The following changes should be applied throughout the code to ensure compatibility with MySQL 8.0:

- Change all `$variable_name` bindings to `:variable_name`.
- Replace `IFNULL` with `COALESCE`.
- Use `FORMAT` instead of `DATE_FORMAT` where appropriate.
- Ensure proper handling of NULL values.
- Consider replacing `NOW()` with `CURRENT_TIMESTAMP`.
- Validate the use of `ELT` and `FIELD` for data type consistency.
- Manage transactions consistently.

By applying these changes, the SQL queries should function correctly with the upgraded MySQL 8.0 database.