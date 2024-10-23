# SQL Query Update Report for TypeScript Code Migration from MySQL 5.7 to 8.0

## Overview

After the upgrade from MySQL 5.7 to 8.0, several queries in the provided TypeScript file (`auto-complete-split.util.ts`) may fail due to changes in SQL syntax, reserved words, and stricter SQL modes. Below are the identified problems along with suggested updates and examples for each failing SQL query.

---

## 1. Use of `bind` in SQL Statements

### Problem
The use of `$variable` for binding parameters in SQL queries is deprecated in MySQL 8.0. Instead, named parameters should be used with `:parameterName`.

### Example
**Current Query:**
```sql
const sql = `
    DELETE FROM external_data
    WHERE office_no = $officeNo
      AND ref_info1 = $refInfo1
      AND ref_info2 = $refInfo2
      AND import_flag = 1
`;
```

### Suggested Update
Change `$variable` to `:variableName`.

**Updated Query:**
```sql
const sql = `
    DELETE FROM external_data
    WHERE office_no = :officeNo
      AND ref_info1 = :refInfo1
      AND ref_info2 = :refInfo2
      AND import_flag = 1
`;
const bind = { officeNo, refInfo1, refInfo2 };
```

---

## 2. Use of `IFNULL()` and `ELT()`

### Problem
The function `IFNULL()` and the `ELT()` function may not yield results as expected with NULL values in MySQL 8.0, given the stricter handling of NULLs.

### Example
**Current Query:**
```sql
sql = `
    UPDATE
        drive_rec_base
    SET
        stamp_start_digitacho_datetime = ELT(FIELD(driving_no, :drivingNos), :stampStartTime)
        ,stamp_leaves_digitacho_datetime = ELT(FIELD(driving_no, :drivingNos), :stampLeavesTime)
    WHERE
        driving_no IN(:drivingNos)
`;
```

### Suggested Update
Use `COALESCE()` instead of `IFNULL()` and ensure that `ELT()` isn't returning NULLs unexpectedly.

**Updated Query:**
```sql
sql = `
    UPDATE
        drive_rec_base
    SET
        stamp_start_digitacho_datetime = COALESCE(ELT(FIELD(driving_no, :drivingNos), :stampStartTime), NOW())
        ,stamp_leaves_digitacho_datetime = COALESCE(ELT(FIELD(driving_no, :drivingNos), :stampLeavesTime), NOW())
    WHERE
        driving_no IN(:drivingNos)
`;
```

---

## 3. Group By Clause

### Problem
In MySQL 8.0, the `ONLY_FULL_GROUP_BY` SQL mode is enabled by default. This requires that any column in the `SELECT` clause must either be an aggregate function or be included in the `GROUP BY` clause.

### Example
**Current Query:**
```sql
sql = `
    SELECT driving_no, ref_driving_id
    FROM drive_rec_place
    WHERE driving_no IN (:drivingNos)
    GROUP BY driving_no
`;
```

### Suggested Update
Ensure all selected fields are in the `GROUP BY` clause or use aggregate functions.

**Updated Query:**
```sql
sql = `
    SELECT driving_no, ref_driving_id
    FROM drive_rec_place
    WHERE driving_no IN (:drivingNos)
    GROUP BY driving_no, ref_driving_id
`;
```

---

## 4. Use of `NOW()`

### Problem
The `NOW()` function in MySQL 8.0 has stricter behavior regarding time zones. If the server time zone isn't set correctly, it can lead to unexpected results.

### Example
**Current Query:**
```sql
sql = `
    INSERT INTO drive_rec_base (createdAt, updatedAt)
    VALUES (NOW(), NOW())
`;
```

### Suggested Update
Use `CURRENT_TIMESTAMP` or ensure that the time zone is correctly set in your application.

**Updated Query:**
```sql
sql = `
    INSERT INTO drive_rec_base (createdAt, updatedAt)
    VALUES (CURRENT_TIMESTAMP, CURRENT_TIMESTAMP)
`;
```

---

## Conclusion

The migration from MySQL 5.7 to 8.0 requires careful attention to the SQL syntax and behavior changes. The above examples illustrate common issues and provide solutions to ensure compatibility with the new database version. Testing these queries thoroughly after implementation is essential to identify any additional issues that may arise.