# Report on SQL Query Failures After MySQL Upgrade from 5.7 to 8.0

## Overview
After upgrading the MySQL database from version 5.7 to 8.0, several segments of the TypeScript code in `hr-rest.controller.ts` are failing due to changes in SQL syntax, reserved keywords, and behaviors introduced in the new version. This report identifies the problematic queries and provides solutions for each.

### 1. JSON Data Handling
**Problem**: MySQL 8.0 introduces stricter handling of JSON data. If the code is trying to access JSON attributes without proper handling, it may fail.

**Example**:
```sql
const parseData = JSON.parse(req.body.requestJson);
```

**Update**: Ensure that the JSON data is properly validated and accessed using `JSON_UNQUOTE()` or using MySQL's JSON functions.

**Mocked Example**:
```sql
SELECT JSON_UNQUOTE(JSON_EXTRACT(req.body.requestJson, '$.key')) AS key_value;
```

### 2. Reserved Keywords
**Problem**: MySQL 8.0 has introduced new reserved keywords. If any of the column names or table names are keywords, they need to be enclosed in backticks.

**Example**:
```sql
const result = await DriveRecRestUtil.select(session.office_no, rj.driving_date, rj.driver_no, rj.typeList);
```

**Update**: Enclose any potentially reserved keywords in backticks.

**Mocked Example**:
```sql
SELECT * FROM `table` WHERE `key` = value;
```

### 3. Default Values for Columns
**Problem**: In MySQL 8.0, certain default values that were previously implicitly accepted may now require explicit definitions.

**Example**:
```ts
rest_hours: rj.rest_hours ?? null,
```

**Update**: Ensure that the model definitions explicitly specify default values that comply with MySQL 8.0.

**Mocked Example**:
```sql
ALTER TABLE `table_name` MODIFY `column_name` INT DEFAULT 0;
```

### 4. Aggregate Functions and GROUP BY
**Problem**: MySQL 8.0 enforces stricter rules on the use of `GROUP BY`. Queries that do not comply with these rules will fail.

**Example**:
```sql
SELECT office_no, COUNT(*) FROM DriveRecRestUtil GROUP BY office_no;
```

**Update**: Ensure all selected columns are either aggregated or included in the `GROUP BY` clause.

**Mocked Example**:
```sql
SELECT office_no, COUNT(*) FROM DriveRecRestUtil GROUP BY office_no, another_column;
```

### 5. Data Type Changes
**Problem**: MySQL 8.0 has introduced changes in data types, such as the handling of `datetime` and `timestamp`.

**Example**:
```ts
const startDateTime = DateUtil.fromDateAndTime(rj.rest_start_date, rj.rest_start_time);
```

**Update**: Ensure that the date and time handling complies with the new data type definitions.

**Mocked Example**:
```sql
SELECT CAST(CONCAT(rj.rest_start_date, ' ', rj.rest_start_time) AS DATETIME);
```

### 6. Deprecation of Certain SQL Modes
**Problem**: Some SQL modes that were allowed in 5.7 may be deprecated in 8.0.

**Example**:
```sql
SELECT * FROM DriveRecRestUtil WHERE some_condition;
```

**Update**: Review the SQL modes being used and ensure that the queries do not rely on deprecated behaviors.

**Mocked Example**:
```sql
SET sql_mode = 'STRICT_TRANS_TABLES';
```

### Conclusion
Each of the identified issues requires careful attention to ensure that the SQL queries in the TypeScript code are compliant with MySQL 8.0. The solutions provided can serve as a guideline for updating the codebase to function correctly with the new version of the database. Testing each query after making changes is essential to ensure that the application behaves as expected.