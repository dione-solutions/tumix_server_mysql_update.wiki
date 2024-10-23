# SQL Query Compatibility Report: Upgrade from MySQL 5.7 to 8.0

This report identifies potential issues in the TypeScript code resulting from the upgrade of the SQL database from version 5.7 to version 8.0. Each section will describe the problematic queries, the expected behavior, and how to update them for compatibility with MySQL 8.0.

## 1. Issues with `DriverDaoUtil.checkAccessToken`

### Problem Description
The method `checkAccessToken` might fail if it uses a deprecated feature or if the access token validation logic does not comply with the stricter SQL modes enforced in MySQL 8.0.

### Example
```sql
SELECT driver_no FROM drivers WHERE access_token = ?
```

### Suggested Update
Ensure that the access token is sanitized and that the SQL mode does not enforce strict checks that could lead to unexpected query failures. 

### Updated Query
```sql
SELECT driver_no FROM drivers WHERE access_token = TRIM(?) AND access_token IS NOT NULL
```

## 2. Issues with `DriverDaoUtil.getTroubleAndFiles`

### Problem Description
Queries involving JOINs or associations may fail due to changes in default SQL modes. MySQL 8.0 has stricter rules regarding NULL handling and joins.

### Example
```sql
SELECT * FROM troubles JOIN driverFilesInfos ON troubles.trouble_no = driverFilesInfos.trouble_no
```

### Suggested Update
Ensure that the join conditions handle NULL values correctly. Use `LEFT JOIN` instead of `JOIN` if necessary.

### Updated Query
```sql
SELECT * FROM troubles LEFT JOIN driverFilesInfos ON troubles.trouble_no = driverFilesInfos.trouble_no
```

## 3. Issues with `DriverDaoUtil.countOldTrouble`

### Problem Description
The counting logic may be affected by changes in how MySQL handles GROUP BY and aggregate functions.

### Example
```sql
SELECT COUNT(*) FROM troubles WHERE driver_no = ? AND trouble_date < ?
```

### Suggested Update
Make sure that the query is compliant with the new SQL modes, and consider using a subquery if necessary.

### Updated Query
```sql
SELECT COUNT(*) FROM troubles WHERE driver_no = ? AND trouble_date < ? AND deleted_flag = 0
```

## 4. Issues with `DriverDaoUtil.createTrouble`

### Problem Description
Inserting new records may fail if the input data does not conform to stricter validation rules in MySQL 8.0.

### Example
```sql
INSERT INTO troubles (office_no, driver_no, trouble_date, comment) VALUES (?, ?, ?, ?)
```

### Suggested Update
Ensure that all fields being inserted are not NULL and meet the expected data types.

### Updated Query
```sql
INSERT INTO troubles (office_no, driver_no, trouble_date, comment) VALUES (?, ?, ?, ?) 
ON DUPLICATE KEY UPDATE updated_at = NOW()
```

## 5. Issues with `DriverDaoUtil.updateDrivingFileInfo`

### Problem Description
Updating records may fail if the specified record does not exist or if the update violates any constraints.

### Example
```sql
UPDATE driverFiles SET file_address = ?, file_ext = ? WHERE driver_file_no = ?
```

### Suggested Update
Include a check for the existence of the record before updating.

### Updated Query
```sql
UPDATE driverFiles SET file_address = ?, file_ext = ? WHERE driver_file_no = ? AND deleted_flag = 0
```

## Conclusion

The upgrade from MySQL 5.7 to 8.0 introduces stricter SQL modes and changes in default behavior that may impact the execution of queries in the provided TypeScript code. The suggested updates focus on ensuring compliance with new rules regarding NULL handling, sanitization, and record existence checks. Testing these changes in a development environment is critical before deploying to production.