# Report on SQL Queries Failing After MySQL Update (5.7 to 8.0)

## Introduction
The recent upgrade from MySQL 5.7 to MySQL 8.0 may have introduced compatibility issues with the existing SQL queries in the TypeScript code provided. This report identifies the problematic SQL segments and recommends updates to ensure compatibility with the new version.

## Identifying the Issues

### 1. **Change in Default SQL Mode**
MySQL 8.0 has changed the default SQL mode to be more strict. This can affect how queries are executed, especially if they rely on implicit conversions or allow certain behaviors that are now forbidden.

#### Problematic Area
While the provided code does not contain direct SQL queries, the utility functions like `TcCargoRegistUtil.deleteCargo` might be impacted by the default SQL mode.

#### Example
```sql
-- Previous behavior in MySQL 5.7
SELECT * FROM cargo WHERE status = 'active' OR status IS NULL;
```
In MySQL 8.0, if SQL mode includes `STRICT_TRANS_TABLES`, the above query might throw an error if `status` is not defined properly.

#### Solution
Ensure that the SQL mode is set appropriately to allow for the necessary behavior, or refactor the SQL queries to avoid reliance on implicit behaviors.

### 2. **Changes in JSON Functions**
MySQL 8.0 has introduced several changes to JSON functions which may affect how JSON data is parsed and manipulated.

#### Problematic Area
The handling of the `parseData` object, particularly if it involves JSON manipulation in the utility functions.

#### Example
```sql
-- Previous behavior in MySQL 5.7
SELECT JSON_EXTRACT(data, '$.key') FROM cargo_data;

-- In MySQL 8.0, ensure that the JSON path is correctly specified.
```

#### Solution
Review the usage of JSON functions and ensure they comply with the updated behavior in MySQL 8.0 by testing the queries independently.

### 3. **Deprecation of Certain Functions**
Some functions that were available in MySQL 5.7 may be deprecated or modified in MySQL 8.0. 

#### Problematic Area
Functions used within utility methods that handle cargo deletion.

#### Example
If any deprecated functions are used, such as `GROUP_CONCAT()` with specific settings, they may fail.

#### Solution
Check the MySQL 8.0 documentation for deprecated functions and replace them with supported alternatives.

### 4. **Changes in Character Set Defaults**
MySQL 8.0 has changed the default character set to `utf8mb4`. This can lead to issues if the application is not expecting this change.

#### Problematic Area
When dealing with string data, particularly if the application has not been updated to handle `utf8mb4`.

#### Example
```sql
-- Previous behavior in MySQL 5.7
CREATE TABLE cargo (name VARCHAR(255));

-- In MySQL 8.0, ensure that the character set is correctly defined.
CREATE TABLE cargo (name VARCHAR(255) CHARACTER SET utf8mb4);
```

#### Solution
Review and update table definitions and any string manipulations to ensure compatibility with `utf8mb4`.

## Conclusion
The migration from MySQL 5.7 to 8.0 necessitates careful examination of existing SQL queries and utility functions. The changes in SQL modes, JSON handling, function deprecations, and character set defaults should all be addressed to ensure the application continues to function correctly.

## Recommendations
1. **Test All Queries**: Conduct thorough testing of all SQL queries, especially those in utility functions.
2. **Review SQL Modes**: Adjust SQL modes as necessary or refactor queries to comply with stricter modes.
3. **Update JSON Handling**: Ensure compliance with new JSON functions and behaviors.
4. **Check for Deprecated Functions**: Replace any deprecated functions with their modern alternatives.
5. **Character Set Compatibility**: Ensure all string manipulations and table definitions are compatible with `utf8mb4`.

By following these recommendations, the application should maintain compatibility with MySQL 8.0 and function as intended.