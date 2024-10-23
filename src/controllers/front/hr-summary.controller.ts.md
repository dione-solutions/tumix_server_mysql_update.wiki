# Report on SQL Query Failures Due to MySQL Update from 5.7 to 8.0

## Overview
The transition from MySQL 5.7 to 8.0 introduces several changes that can affect existing SQL queries and their execution. This report aims to identify potential issues in the provided TypeScript code related to SQL queries and how they can be resolved to ensure compatibility with MySQL 8.0.

## Identified Issues and Fixes

### 1. Use of `JSON` data type
**Problem:**
In MySQL 8.0, handling JSON data has been improved, but if any queries or data manipulations expect a different data type or improperly formatted JSON, they may fail.

**Example:**
If `requestJson` in `req.body` is malformed or not properly parsed, the JSON operations will throw an error.

**Fix:**
Ensure proper validation and error handling of JSON. When parsing JSON, wrap it in a try-catch block.

```ts
let parseData = {};
try {
    if (req.body.requestJson) {
        parseData = JSON.parse(req.body.requestJson);
    } else {
        parseData = req.body;
    }
} catch (error) {
    return res.status(400).send({ message: "Invalid JSON format." });
}
```

### 2. Changes in SQL Mode
**Problem:**
MySQL 8.0 has stricter SQL modes by default, which can affect queries that are not compliant with these modes. For example, if there are implicit conversions or group by columns not explicitly stated, it may result in errors.

**Example:**
Queries that rely on implicit conversions or select non-aggregated columns without being part of a group by clause.

**Fix:**
Make sure to explicitly state all selected columns in group by queries and avoid implicit conversions.

```sql
SELECT driver_no, work_type, SUM(binding_time) as total
FROM binding_time_table
GROUP BY driver_no, work_type;
```

### 3. Reserved Keywords
**Problem:**
Some identifiers may become reserved keywords in MySQL 8.0. For instance, `order` and `group` are reserved, and if they are used as column names, they need to be properly escaped.

**Example:**
If any queries use `order` or `group` as column names, they should be enclosed in backticks.

**Fix:**
Use backticks for identifiers that are reserved keywords.

```sql
SELECT `order`, `group` FROM `your_table`;
```

### 4. Deprecation of Certain Functions
**Problem:**
Certain functions that were available in MySQL 5.7 may be deprecated in 8.0, leading to runtime errors.

**Example:**
If any deprecated functions are used in the queries, they need to be replaced with alternatives.

**Fix:**
Check the [MySQL 8.0 documentation](https://dev.mysql.com/doc/relnotes/mysql/8.0/en/) for deprecated functions and replace them with the recommended alternatives.

### 5. Character Set Changes
**Problem:**
MySQL 8.0 defaults to `utf8mb4` character set, which may cause issues if strings are not properly handled or if they exceed the allowed length.

**Example:**
If any strings are inserted or compared without considering the character set, it may result in truncated data or errors.

**Fix:**
Ensure that all string data is handled correctly, and consider the character set in your SQL queries.

```sql
SET NAMES 'utf8mb4';
```

## Conclusion
The migration from MySQL 5.7 to 8.0 can introduce several challenges in existing SQL queries. It is crucial to validate JSON data, adhere to stricter SQL modes, escape reserved keywords, replace deprecated functions, and handle character sets properly. By implementing the recommended fixes, the TypeScript code can be made compatible with MySQL 8.0, ensuring seamless functionality.