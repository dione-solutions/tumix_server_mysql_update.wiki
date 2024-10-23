# SQL Compatibility Report for Database Upgrade from MySQL 5.7 to 8.0

This report outlines the potential issues found in the TypeScript code that may cause SQL queries to fail after upgrading the MySQL database from version 5.7 to 8.0. Each identified issue includes a description of the problem, a mocked example, and a proposed solution to ensure compatibility with the new database version.

---

## 1. **Use of `IFNULL` and `NULL` Handling**

### Problem
In MySQL 8.0, the behavior of `IFNULL` and other null-related functions may lead to unexpected results. Additionally, the handling of dates and times has become stricter.

### Example Query
```sql
ifnull(truncate(time_to_sec(ims.binding_time)/60,0),0) as total_binding_time
```

### Proposed Solution
Use `COALESCE` instead of `IFNULL` for better clarity and compatibility. 

### Updated Code
```sql
COALESCE(truncate(time_to_sec(ims.binding_time)/60,0),0) as total_binding_time
```

---

## 2. **Date Formatting Functions**

### Problem
The `DATE_FORMAT` function in MySQL 8.0 may not work as expected if the date's format is not compatible with the new standards.

### Example Query
```sql
and date_format(cm.cal_date,'%Y%m') = :drivingMonth
```

### Proposed Solution
Ensure that the date format is compatible and consider using `DATE_FORMAT` more explicitly, or switch to `DATE` functions.

### Updated Code
```sql
and DATE_FORMAT(cm.cal_date, '%Y%m') = :drivingMonth
```

---

## 3. **Use of `SEC_TO_TIME` and `TIME_FORMAT`**

### Problem
In MySQL 8.0, the behavior of `SEC_TO_TIME` and `TIME_FORMAT` may change, especially when dealing with null values.

### Example Query
```sql
TIME_FORMAT(SEC_TO_TIME(IFNULL(SUM(TIME_TO_SEC(T1.official_rest_time)),0)),'%H:%i:00')
```

### Proposed Solution
Check for null values before using these functions to ensure that they don't return unexpected results.

### Updated Code
```sql
TIME_FORMAT(SEC_TO_TIME(COALESCE(SUM(TIME_TO_SEC(T1.official_rest_time)), 0)), '%H:%i:00')
```

---

## 4. **String Concatenation with `CONCAT`**

### Problem
The `CONCAT` function's behavior might differ in terms of handling nulls, which could result in unexpected outputs.

### Example Query
```sql
concat(u.last_name, "　", u.first_name) as mail_user_name
```

### Proposed Solution
Use `COALESCE` to ensure that null values are handled properly.

### Updated Code
```sql
CONCAT(COALESCE(u.last_name, ''), "　", COALESCE(u.first_name, '')) as mail_user_name
```

---

## 5. **Use of `UNION ALL` with NULL Handling**

### Problem
In MySQL 8.0, `UNION ALL` may not handle null values as expected, leading to unexpected results.

### Example Query
```sql
SELECT ...
FROM mail_group_user mgu
INNER JOIN user u ON ...
WHERE ...
UNION ALL
SELECT ...
FROM mail_group_user mgu
INNER JOIN improvement_standards_mail_destination ism ON ...
```

### Proposed Solution
Explicitly check for null values in both parts of the union to ensure consistent results.

### Updated Code
```sql
SELECT ...
FROM mail_group_user mgu
INNER JOIN user u ON ...
WHERE u.deletedAt IS NULL
UNION ALL
SELECT ...
FROM mail_group_user mgu
INNER JOIN improvement_standards_mail_destination ism ON ...
WHERE ism.deletedAt IS NULL
```

---

## Summary

The migration from MySQL 5.7 to 8.0 may introduce subtle changes in SQL behavior, particularly around null handling, date formatting, and string concatenation. The proposed updates aim to ensure compatibility with the new version while maintaining the original functionality of the queries.

Please review and implement these changes in the relevant portions of the TypeScript code to ensure a smooth transition to MySQL 8.0.