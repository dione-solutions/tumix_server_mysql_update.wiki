# Report: SQL Query Failures due to MySQL Upgrade (5.7 to 8.0)

This report identifies the failing SQL queries in the provided TypeScript code after an upgrade from MySQL version 5.7 to 8.0. Each identified issue includes a description of the problem, a mocked example, and suggestions for updating the query to ensure compatibility with the new database version.

## 1. Deprecated SQL Syntax

### Problem
In MySQL 8.0, certain SQL features and syntax have been deprecated or modified. For instance, the use of `GROUP_CONCAT` without explicit ordering can lead to inconsistent results.

### Example
The following query uses `GROUP_CONCAT` without specifying an order:

```sql
GROUP_CONCAT(
    CASE
        WHEN drive_rec_base.holiday = ${DRIVE_REC_BASE_HOLIDAY.PAID_HOLIDAY} THEN DATE_FORMAT(cal_master.cal_date, '%c/%e')
        ...
    END
    SEPARATOR '、'
)
```

### Solution
Add `ORDER BY` within the `GROUP_CONCAT` to ensure consistent results:

```sql
GROUP_CONCAT(
    CASE
        WHEN drive_rec_base.holiday = ${DRIVE_REC_BASE_HOLIDAY.PAID_HOLIDAY} THEN DATE_FORMAT(cal_master.cal_date, '%c/%e')
        ...
    END
    ORDER BY cal_master.cal_date
    SEPARATOR '、'
)
```

---

## 2. Changes in `IF` and `CASE` Syntax

### Problem
MySQL 8.0 has modified how the `IF` function and `CASE` statements are interpreted. Using `IF` without parentheses may lead to unexpected behavior.

### Example
The following query uses `IF` without parentheses:

```sql
if(dayofmonth(cal_master.cal_date) <= :attendanceDeadline, DATE_FORMAT(cal_master.cal_date, '%Y/%m'), DATE_FORMAT(date_add(cal_master.cal_date, interval 1 month), '%Y/%m')) month,
```

### Solution
Wrap the `IF` condition in parentheses:

```sql
IF(dayofmonth(cal_master.cal_date) <= :attendanceDeadline, DATE_FORMAT(cal_master.cal_date, '%Y/%m'), DATE_FORMAT(DATE_ADD(cal_master.cal_date, INTERVAL 1 MONTH), '%Y/%m')) AS month,
```

---

## 3. Use of `deletedAt` with NULL Checks

### Problem
In MySQL 8.0, using `IS NULL` checks with a column that has been soft-deleted (like `deletedAt`) may need to be explicitly handled depending on the model's definition.

### Example
The following query has an implicit check for `deletedAt`:

```sql
WHERE driver.deletedAt IS NULL
```

### Solution
Ensure that the soft-delete logic is explicitly defined in the model or add appropriate checks in the SQL:

```sql
WHERE (driver.deletedAt IS NULL OR driver.deletedAt = '')
```

---

## 4. Implicit Type Conversion

### Problem
MySQL 8.0 is stricter with type conversions, especially with string and numeric types. Implicit conversions may lead to unexpected results or errors.

### Example
The following query implicitly converts values:

```sql
paidHoliday[`count_${countPerMonthRecord.month}`] = Number(countPerMonthRecord.count);
```

### Solution
Ensure explicit type conversion using appropriate SQL functions:

```sql
CAST(countPerMonthRecord.count AS UNSIGNED)
```

---

## Summary of Changes
Here’s a summary of the changes that need to be made for compatibility with MySQL 8.0:

1. **Add explicit ordering in `GROUP_CONCAT`.**
2. **Wrap `IF` conditions in parentheses.**
3. **Explicitly handle `deletedAt` checks.**
4. **Use explicit type casting where necessary.**

---

By implementing these changes, the SQL queries will be updated to work seamlessly with MySQL version 8.0, ensuring the application's functionality remains intact after the database upgrade.