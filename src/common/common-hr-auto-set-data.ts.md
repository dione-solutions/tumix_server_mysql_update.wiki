# Report on SQL Queries Failing After Database Update from MySQL 5.7 to 8.0

## Overview
After upgrading from MySQL version 5.7 to 8.0, several SQL queries within the TypeScript code have begun to fail. The issues primarily stem from changes in SQL syntax, reserved keywords, and default SQL modes that have been modified in version 8.0. Below, I will outline the segments of code that are likely failing, the reasons for the failures, and suggested updates to make them compatible with version 8.0.

---

### 1. **Use of Reserved Keywords**
#### Failing Segment
```ts
await DriveRecRestUtil.deleteAutoRestTime(workingData.driving_no, AUTO_REST_TIME_CODE, tran);
```

#### Problem
In MySQL 8.0, certain keywords have been reserved that may not have been in 5.7. If `delete` or `auto` is used as a column name or table name in the database schema, it will cause conflicts.

#### Solution
To prevent issues with reserved keywords, ensure that all identifiers (table names, column names) are enclosed in backticks. For example:
```sql
DELETE FROM `your_table` WHERE `driving_no` = ? AND `code` = ?
```

#### Mocked Example
If `delete` was a column name:
```sql
SELECT * FROM `your_table` WHERE `delete` = 1; 
```

---

### 2. **JSON Functions and Syntax**
#### Failing Segment
```ts
if (timelineChipsInfo && timelineChipsInfo["chipData"]) {
    for (const cdata of timelineChipsInfo["chipData"]) {
        // ...
    }
}
```

#### Problem
MySQL 8.0 has improved support for JSON data types, and the syntax may have changed or require explicit casting in some cases. If the `timelineChipsInfo` is being fetched from a JSON column, ensure proper JSON functions are used.

#### Solution
Use the `JSON_UNQUOTE` and `JSON_EXTRACT` functions where necessary. For example:
```sql
SELECT JSON_UNQUOTE(JSON_EXTRACT(timelineChipsInfo, '$.chipData')) AS chipData FROM your_table;
```

#### Mocked Example
If you're extracting data:
```sql
SELECT JSON_UNQUOTE(JSON_EXTRACT(timelineChipsInfo, '$.chipData')) FROM your_table;
```

---

### 3. **Datetime Handling Changes**
#### Failing Segment
```ts
const startDateTime = new Date(moment(start_datetime).format("YYYY-MM-DD HH:mm:ss"));
```

#### Problem
Datetime handling might differ between versions. Ensure that all datetime comparisons are valid and properly formatted.

#### Solution
Use the `STR_TO_DATE` function for explicit datetime conversions and ensure that you are using the correct timezone settings. For example:
```sql
SELECT STR_TO_DATE('2023-01-01 10:00:00', '%Y-%m-%d %H:%i:%s');
```

#### Mocked Example
To convert a string to datetime:
```sql
SELECT STR_TO_DATE('2023-01-01 10:00:00', '%Y-%m-%d %H:%i:%s') AS formattedDate;
```

---

### 4. **Default SQL Modes**
#### Failing Segment
```ts
await DriverDaoUtil.bulkInsertDriveRecRestForLinkData(restList, tran);
```

#### Problem
MySQL 8.0 has stricter default SQL modes (like `STRICT_TRANS_TABLES`). This means that any data inconsistencies (like inserting NULL into a non-nullable column) will throw errors.

#### Solution
Review the data being inserted and ensure it complies with the new SQL modes. You might need to handle exceptions or provide default values where necessary.

#### Mocked Example
If you were trying to insert a NULL value into a non-nullable column:
```sql
INSERT INTO your_table (non_nullable_column) VALUES (NULL); -- This will fail
```
Instead, ensure you provide a valid value:
```sql
INSERT INTO your_table (non_nullable_column) VALUES ('default_value');
```

---

### Conclusion
These updates and checks should help ensure compatibility with MySQL 8.0. Ensure to test each query after modifying to confirm they work as intended. Additionally, review the MySQL 8.0 migration guide for any other potential issues that may arise during the transition.