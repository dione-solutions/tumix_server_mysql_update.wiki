# SQL Query Update Report for Migration from MySQL 5.7 to 8.0

## Overview

The migration from MySQL 5.7 to 8.0 introduces several changes that could affect the queries used in the TypeScript code above. Below is a detailed report of potential issues, along with suggested updates for each failing SQL query.

---

## 1. **Default Values for Columns**

### Problem Description
In MySQL 8.0, the handling of default values has become stricter. If any column is defined with a default value, it cannot be explicitly set to `NULL` unless it is defined to allow `NULL`. This can cause `INSERT` or `UPDATE` queries to fail if they attempt to set a default value to `NULL`.

### Affected Queries
- **Insert Query in `create` method**

### Example of Failing Query
```sql
INSERT INTO drive_records (office_no, driving_date, driver_no, truck_no, highway_seq, driving_no, departure_ic, arrival_ic, expressway_amount, salary_month, created_office_no, created_user_no, updated_user_no) 
VALUES (NULL, '2023-10-01', 'D123', 'T456', 1, 'DN789', 'IC1', 'IC2', 1000, '2023-10', NULL, 'U001', 'U001');
```

### Suggested Update
Ensure that columns that should not be `NULL` have a valid value provided or modify the database schema to allow `NULL`.
```ts
const values = {
    office_no: session.office_no, // Ensure this is not NULL
    driving_date: rj.driving_date, // Check for NULL
    // Other fields...
};
```

---

## 2. **Reserved Keywords**

### Problem Description
MySQL 8.0 has introduced new reserved keywords that may conflict with existing column names. Queries using these column names without backticks can cause errors.

### Affected Queries
- **Select Query in `getData` method**

### Example of Failing Query
```sql
SELECT * FROM drive_records WHERE driving_date = '2023-10-01' AND driver_no = 'D123';
```

### Suggested Update
If `driving_date` or `driver_no` are reserved keywords, enclose them in backticks.
```sql
SELECT * FROM drive_records WHERE `driving_date` = '2023-10-01' AND `driver_no` = 'D123';
```

---

## 3. **JSON Data Handling**

### Problem Description
MySQL 8.0 has improved JSON data handling capabilities. If the application relies on older JSON functions that are deprecated, it may cause issues.

### Affected Queries
- **Various JSON-related operations in `DriveRecHighwayUtil`**

### Example of Failing Query
```sql
SELECT JSON_EXTRACT(data, '$.key') FROM drive_records WHERE id = 1;
```

### Suggested Update
Use the updated JSON functions as specified in the MySQL 8.0 documentation.
```sql
SELECT JSON_UNQUOTE(JSON_EXTRACT(data, '$.key')) FROM drive_records WHERE id = 1;
```

---

## 4. **Character Set Issues**

### Problem Description
MySQL 8.0 defaults to `utf8mb4` character set, which might affect string comparisons and storage if the previous database was configured differently.

### Affected Queries
- **Insert and Update Queries that involve string fields**

### Example of Failing Query
```sql
INSERT INTO drive_records (office_no, driver_no) VALUES ('001', 'D123');
```

### Suggested Update
Ensure that all string data conforms to the `utf8mb4` character set. Update the database schema if necessary.
```sql
ALTER TABLE drive_records CONVERT TO CHARACTER SET utf8mb4;
```

---

## Conclusion

The migration from MySQL 5.7 to 8.0 introduces various changes that could affect existing SQL queries in the TypeScript application. The above report outlines potential issues with affected queries, examples of the failing SQL, and suggested updates to ensure compatibility with the new database version. It is crucial to test each query thoroughly after applying the changes to ensure that the application functions as expected.