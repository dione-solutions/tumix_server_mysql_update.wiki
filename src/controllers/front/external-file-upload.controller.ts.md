# SQL Query Compatibility Report for MySQL Upgrade from 5.7 to 8.0

## Overview
The upgrade from MySQL version 5.7 to version 8.0 introduced several changes that may affect the SQL queries used in the application. The following report identifies potential issues in the SQL logic within the provided TypeScript code, including direct queries and queries executed through Sequelize. Each section describes the problem, provides a mocked example, and offers guidance on how to fix the issue.

---

## 1. **Reserved Keywords**
### Problem:
MySQL 8.0 has introduced new reserved keywords. If any existing table or column names conflict with these keywords, it can lead to SQL errors.

### Example:
If a table or column name used in the queries is now a reserved keyword in MySQL 8.0, it needs to be quoted.

#### Mocked Example:
```sql
SELECT * FROM `user`;  -- If 'user' is a reserved keyword, use backticks.
```

### Solution:
Use backticks around any identifiers that may conflict with reserved keywords.

```ts
const errorLogs = await ExternalFileUploadUtil.getErrorLogs(user.office_no, rj.userNo);
```

If `user` is a reserved keyword, change it to:

```sql
SELECT * FROM `user` WHERE `office_no` = ? AND `user_no` = ?;
```

---

## 2. **Strict SQL Mode**
### Problem:
MySQL 8.0 enables strict SQL mode by default, which can cause queries to fail if they attempt to insert invalid data (e.g., NULL into a NOT NULL column).

### Example:
```sql
INSERT INTO log (id, office_no, user_no) VALUES (NULL, 1, NULL);
```
This will fail if `user_no` is defined as NOT NULL.

### Solution:
Ensure that all inputs conform to the schema. Validate data before insertion.

```ts
if (parseData.userNo) {
    await ExternalFileUploadUtil.insertLog(parseData);
} else {
    throw new ApplicationError("User number is required.");
}
```

---

## 3. **JSON Data Type Handling**
### Problem:
MySQL 8.0 has improved support for JSON data types. If any JSON data is being processed without proper handling, it may lead to unexpected behaviors.

### Example:
```sql
SELECT JSON_EXTRACT(data, '$.key') FROM logs;
```

### Solution:
Ensure that JSON data is properly structured and accessed. Convert any JSON data to a valid format before executing queries.

```ts
const jsonData = JSON.stringify(parseData);
await ExternalFileUploadUtil.insertLog(jsonData);
```

---

## 4. **Default Character Set and Collation Changes**
### Problem:
MySQL 8.0 uses `utf8mb4` as the default character set. If the database schema was set to a different character set, it may lead to character encoding issues.

### Example:
If the database was previously using `latin1`, inserting UTF-8 characters might cause issues.

### Solution:
Ensure that your database and tables are set to `utf8mb4` to avoid character set issues.

```sql
ALTER DATABASE your_database CHARACTER SET = utf8mb4 COLLATE = utf8mb4_unicode_ci;
```

---

## 5. **Changes in the Handling of NULL Values**
### Problem:
MySQL 8.0 has changed the way NULL values are handled in comparisons and can lead to unexpected results if not properly managed.

### Example:
```sql
SELECT * FROM logs WHERE user_no = NULL; -- This will not match any rows.
```

### Solution:
Use the `IS NULL` condition instead of the equality operator.

```sql
if (rj.userNo === null) {
    const errorLogs = await ExternalFileUploadUtil.getErrorLogs(user.office_no, null);
} else {
    const errorLogs = await ExternalFileUploadUtil.getErrorLogs(user.office_no, rj.userNo);
}
```

---

## Conclusion
Careful examination of the SQL queries and their execution environment is necessary after upgrading to MySQL 8.0. The issues highlighted above should be addressed to ensure compatibility and to prevent runtime errors. It is recommended to thoroughly test all functionalities that rely on database interactions following the upgrade.