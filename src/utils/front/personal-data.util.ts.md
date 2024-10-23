# SQL Query Update Report for MySQL 8.0 Compatibility

This report identifies SQL queries in the provided TypeScript code that are likely to fail due to changes introduced in MySQL version 8.0. Each section outlines the affected query, the reason for failure, and recommendations for modifications to ensure compatibility with the new database version.

---

## 1. Use of `$variable` Syntax for Bind Parameters

### Problem:
The queries use the `$variable` syntax (e.g., `$userNo`, `$officeNo`) for bind parameters. This syntax is not supported in MySQL 8.0 with Sequelize. Instead, the `:variable` syntax should be used.

### Affected Queries:
- All queries that use `$userNo` and `$officeNo` as bind parameters.

### Example Update:
**Before:**
```sql
INSERT INTO backup_personal_data
SELECT 
    'driver', 
    office_no, 
    driver_no, 
    sei, 
    mei, 
    sei_kana, 
    mei_kana, 
    tel, 
    tel_for_search, 
    null, 
    null, 
    null, 
    $userNo, 
    NOW(), 
    $userNo, 
    NOW()
FROM driver d
WHERE d.office_no = $officeNo
```

**After:**
```sql
INSERT INTO backup_personal_data
SELECT 
    'driver', 
    office_no, 
    driver_no, 
    sei, 
    mei, 
    sei_kana, 
    mei_kana, 
    tel, 
    tel_for_search, 
    null, 
    null, 
    null, 
    :userNo, 
    NOW(), 
    :userNo, 
    NOW()
FROM driver d
WHERE d.office_no = :officeNo
```

---

## 2. Use of `ELT` and `FIELD` Functions

### Problem:
The usage of `ELT` and `FIELD` functions in the `UPDATE` statements may have compatibility issues, especially if the data types are mismatched.

### Affected Queries:
- `updateDriverToMask`
- `updateSupplierUserToMask`
- `updateUserToMask`

### Example Update:
**Before:**
```sql
SET
    sei = ELT(FIELD(driver_no, :nos), :seis)
```

**After:**
Make sure the data types for `driver_no` and `nos` are compatible, otherwise consider using a different approach like a `CASE` statement.

```sql
SET
    sei = CASE 
           WHEN driver_no = :nos[0] THEN :seis[0]
           WHEN driver_no = :nos[1] THEN :seis[1]
           ...
           END
```

---

## 3. Implicit Join Syntax

### Problem:
The implicit join syntax used in the `UPDATE` statements has been deprecated in MySQL 8.0. It is better to use explicit `JOIN` syntax.

### Affected Queries:
- `updateTruckNumberSettingToMask`
- `updateAgreementToMask`
- `updateCargoLoadPlaceToMask`

### Example Update:
**Before:**
```sql
UPDATE truck_number_setting tns, (
    SELECT ...
) t SET ...
WHERE ...
```

**After:**
```sql
UPDATE truck_number_setting tns
JOIN (
    SELECT ...
) t ON t.truck_number_setting_no = tns.truck_number_setting_no
SET ...
WHERE ...
```

---

## 4. Use of `NOW()` Function

### Problem:
While `NOW()` is supported, ensure that the context in which it is used aligns with the new strict mode settings in MySQL 8.0.

### Affected Queries:
- Any queries using `NOW()` in `SET` clauses.

### Example Update:
Ensure that you are not relying on `NOW()` in contexts where strict mode might expect a specific format.

**Before:**
```sql
SET updatedAt = NOW()
```

**After:**
Check if you need to format the timestamp or if it needs to be in UTC.

---

## 5. Logical Deletion Queries

### Problem:
Logical deletion queries may not properly handle the data types for `destroy_flag` or timestamp fields, especially if the table structure has changed.

### Affected Queries:
- `deleteExternalData`
- `deleteLogHrImport`
- `deleteRetryError`

### Example Update:
**Before:**
```sql
SET destroy_flag = 1, deletedAt = NOW()
```

**After:**
Ensure that the fields `destroy_flag` and `deletedAt` are the correct types, and consider validating them before setting.

---

## Conclusion

The provided TypeScript code includes several SQL queries that need updates to ensure compatibility with MySQL 8.0. The main changes involve updating bind parameter syntax, using explicit join syntax, and ensuring that data types are compatible. Testing these queries after modification in a development environment is recommended to confirm their functionality.