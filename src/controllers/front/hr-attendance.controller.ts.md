# SQL Migration Report for `hr-attendance.controller.ts`

Following the update from MySQL version 5.7 to 8.0, several SQL queries in the provided TypeScript code have encountered compatibility issues. Below is a detailed report on the identified problems, along with mock examples and recommendations for updating the queries.

---

## 1. `select` Queries with Implicit Casting

### Problem:
MySQL 8.0 enforces stricter rules on implicit casting, especially when dealing with date and time formats. If any of the date or time values are not in the expected format, the query might fail.

### Example:
```ts
const drive_rec_base = await DriveRecBase.findOne({ where: { driving_no: driving_no }, transaction: tran });
```

### Solution:
Ensure that all date values are explicitly formatted and match the expected SQL format. Use `moment` to format dates properly.

#### Updated Code:
```ts
const formattedDrivingNo = moment(driving_no).format("YYYY-MM-DD HH:mm:ss");
const drive_rec_base = await DriveRecBase.findOne({ where: { driving_no: formattedDrivingNo }, transaction: tran });
```

---

## 2. String Comparisons with NULL Values

### Problem:
MySQL 8.0 treats string comparisons differently, especially when NULL values are involved. Queries that rely on implicit handling of NULL may lead to unexpected results.

### Example:
```ts
if (!drive_rec_rest) {
    throw new ApplicationError('戻り対象のdrive_rec_restが見つかりませんでした。');
}
```

### Solution:
Add explicit checks for NULL values before making comparisons.

#### Updated Code:
```ts
if (drive_rec_rest === null || drive_rec_rest === undefined) {
    throw new ApplicationError('戻り対象のdrive_rec_restが見つかりませんでした。');
}
```

---

## 3. Use of `GROUP BY` without Aggregation

### Problem:
MySQL 8.0 requires that all columns in a `SELECT` statement that are not aggregate functions must be included in the `GROUP BY` clause. Queries that do not conform may fail.

### Example:
```sql
SELECT driver_no, COUNT(*) FROM DriveRecBase GROUP BY driver_no;
```

### Solution:
Ensure that all non-aggregated columns are included in the `GROUP BY` clause.

#### Updated Query:
```sql
SELECT driver_no, COUNT(*) FROM DriveRecBase GROUP BY driver_no, another_column;
```

---

## 4. `JSON` Handling

### Problem:
MySQL 8.0 has improved support for JSON data types. However, if the queries were using older syntax, they may fail.

### Example:
```sql
SELECT JSON_EXTRACT(data, '$.key') FROM table;
```

### Solution:
Use the `->` operator for JSON extraction to ensure compatibility with the new version.

#### Updated Query:
```sql
SELECT data->'$.key' FROM table;
```

---

## 5. Deprecation of `GROUP BY` Behavior

### Problem:
MySQL 8.0 has changed the default SQL mode to include `ONLY_FULL_GROUP_BY`, which enforces stricter `GROUP BY` requirements.

### Example:
```sql
SELECT driver_no, MAX(start_datetime) FROM DriveRecBase GROUP BY driver_no;
```

### Solution:
Make sure that all selected fields are either aggregated or included in the `GROUP BY` clause.

#### Updated Query:
```sql
SELECT driver_no, MAX(start_datetime) FROM DriveRecBase GROUP BY driver_no;
```

---

## 6. Changes in the `LIKE` Operator Behavior

### Problem:
The behavior of the `LIKE` operator has become stricter in MySQL 8.0, especially regarding case sensitivity.

### Example:
```sql
SELECT * FROM Users WHERE name LIKE 'john%';
```

### Solution:
Use `COLLATE` to define the case sensitivity explicitly.

#### Updated Query:
```sql
SELECT * FROM Users WHERE name LIKE 'john%' COLLATE utf8mb4_general_ci;
```

---

## Conclusion

Each of the identified issues requires careful consideration and updates to ensure compatibility with MySQL 8.0. The provided examples demonstrate how to mitigate these problems. It is essential to thoroughly test all queries after making these changes to confirm that they function correctly in the new environment.