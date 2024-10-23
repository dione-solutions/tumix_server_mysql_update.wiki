# SQL Compatibility Report: Migration from MySQL 5.7 to 8.0

## Overview
This report identifies potential SQL queries in the provided TypeScript code that may fail due to changes in MySQL from version 5.7 to version 8.0. It outlines the problems, provides mocked examples, and suggests updates to ensure compatibility with the new database version.

## Identified Issues and Solutions

### 1. **Implicit Default Values for Columns**
In MySQL 8.0, the default behavior for certain data types (like `TIMESTAMP` and `DATETIME`) has changed. If a column is defined without a default value, it defaults to `NULL`. This can lead to issues if the application expects a non-null value.

**Affected Code Segment:**
```ts
const cargoQsha = {
    speed_qsha: parseData["speed_qsha"] ?? 0,
    close_datetime: moment(),
    open_datetime: moment()
}
```

**Mocked Example:**
```sql
-- Original table definition (may work in 5.7)
CREATE TABLE cargo_qsha (
    id INT AUTO_INCREMENT PRIMARY KEY,
    close_datetime TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    open_datetime TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- New behavior in 8.0 might require explicit defaults
CREATE TABLE cargo_qsha (
    id INT AUTO_INCREMENT PRIMARY KEY,
    close_datetime TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    open_datetime TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

**Solution:**
Ensure that all relevant columns have appropriate default values defined in the table schema.

### 2. **Reserved Keywords**
MySQL 8.0 has introduced new reserved keywords that may conflict with existing identifiers in your queries. For example, `JSON`, `GROUP`, `ORDER`, and `FILTER` are now reserved.

**Affected Code Segment:**
```ts
const cQsha: CargoQsha[] = await CargoQsha.findAll({
    where: { cargo_no: parseData["cargo_no"] },
    transaction: t
});
```

**Mocked Example:**
```sql
-- If 'group' is used as a column name
SELECT * FROM cargo_qsha WHERE `group` = 'some_value';
```

**Solution:**
Review and update any identifiers that conflict with reserved keywords by enclosing them in backticks or renaming them.

### 3. **Changes in SQL Modes**
MySQL 8.0 has stricter SQL modes that can lead to errors if your queries don't comply with them. For instance, `STRICT_TRANS_TABLES` mode will reject any inserts that would result in invalid data.

**Affected Code Segment:**
```ts
const response = await cargoEditUtil.cargoUpdate(parseData, t, user);
```

**Mocked Example:**
```sql
-- Inserting NULL into a NOT NULL column
INSERT INTO cargo_qsha (cargo_no, amount_text) VALUES (NULL, '100');
```

**Solution:**
Ensure that all data being inserted or updated conforms to the schema requirements (e.g., no NULLs in NOT NULL columns).

### 4. **JSON Data Type Handling**
If any of the queries involve JSON data types, ensure that the usage of JSON functions is compatible with MySQL 8.0. Functions like `JSON_EXTRACT`, `JSON_ARRAY`, etc., may have updated syntax or behaviors.

**Affected Code Segment:**
```ts
const parseData = req.body.requestJson ? JSON.parse(req.body.requestJson) : req.body;
```

**Mocked Example:**
```sql
-- Extracting data from JSON
SELECT JSON_UNQUOTE(JSON_EXTRACT(column_name, '$.key')) FROM table_name;
```

**Solution:**
Verify that all JSON-related queries use the correct functions and syntax as per MySQL 8.0 documentation.

### 5. **Deprecation of Certain SQL Functions**
Some SQL functions may be deprecated in MySQL 8.0. Ensure that any such functions are replaced with their recommended alternatives.

**Affected Code Segment:**
```ts
await TcCargoQkaUtil.saveEditCargoQsha(t, user, rj);
```

**Mocked Example:**
```sql
-- If a deprecated function is used
SELECT OLD_FUNCTION(column_name) FROM table_name;
```

**Solution:**
Replace deprecated functions with their recommended alternatives as per MySQL 8.0 documentation.

## Conclusion
The migration from MySQL 5.7 to 8.0 requires careful consideration of changes in default behaviors, reserved keywords, stricter SQL modes, and potential deprecations. It is crucial to thoroughly test all SQL queries and ensure compliance with the new standards to prevent runtime errors.

**Next Steps:**
1. Review the database schema for default values and reserved keywords.
2. Update the TypeScript code to handle stricter SQL modes and deprecated functions.
3. Conduct comprehensive testing against a MySQL 8.0 instance to identify any remaining issues.

By addressing these potential issues, the application will be better positioned to function correctly with MySQL 8.0.