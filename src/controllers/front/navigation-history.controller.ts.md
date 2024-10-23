# Report on SQL Query Failures After Database Update from MySQL 5.7 to 8.0

## Overview

This report identifies potential issues in the provided TypeScript code after an upgrade from MySQL 5.7 to 8.0. Specific changes in SQL syntax and behavior in version 8.0 may cause the application to fail during database interactions.

### Identified Issues

1. **Default SQL Mode Changes**
   - **Description**: MySQL 8.0 has stricter SQL modes by default compared to 5.7. The `ONLY_FULL_GROUP_BY` mode is enabled, which can cause queries that rely on non-aggregated columns in `SELECT` statements without a corresponding `GROUP BY` clause to fail.
   - **Example**: If there are queries in the `NavigationHistory` model that do not adhere to this new requirement, they will break.
   - **Fix**: Ensure that all `SELECT` queries that use aggregation functions also include all non-aggregated fields in the `GROUP BY` clause.

   ```sql
   -- Failing example
   SELECT office_no, COUNT(*) FROM NavigationHistory; 

   -- Updated example
   SELECT office_no, COUNT(*) FROM NavigationHistory GROUP BY office_no;
   ```

2. **Data Type Changes**
   - **Description**: Some data types have been deprecated or altered in behavior. For instance, `TINYINT(1)` is often used for boolean values, but its behavior has changed slightly.
   - **Example**: If the `url` field is defined as `TINYINT(1)` in the database, it might not behave as expected when passed as a boolean value.
   - **Fix**: Ensure that all boolean values use the appropriate data type, such as `BOOLEAN` or `BIT`.

   ```sql
   -- Failing example
   SELECT * FROM NavigationHistory WHERE is_active = 1;

   -- Updated example
   SELECT * FROM NavigationHistory WHERE is_active = TRUE; 
   ```

3. **Strict Mode for Inserting NULL Values**
   - **Description**: MySQL 8.0 has stricter rules regarding inserting `NULL` values into columns that do not allow them. If the application is trying to insert `NULL` values into non-nullable fields, it will fail.
   - **Example**: If any of the fields in the `val` object in `createNavigationHistory` can be `undefined`, this will lead to errors.
   - **Fix**: Ensure that all fields in the `val` object are validated before the insert operation.

   ```ts
   // Failing code
   const val = {
       office_no: session.office_no,
       user_no: session.user_no,
       service: rj.service, // could be undefined
       url: rj.url, // could be undefined
       ...
   };

   // Updated code
   const val = {
       office_no: session.office_no,
       user_no: session.user_no,
       service: rj.service || 'default_service', // provide default value
       url: rj.url || '', // provide default value
       ...
   };
   ```

4. **Changes in JSON Handling**
   - **Description**: MySQL 8.0 introduces better support for JSON data types, but it also changes how JSON values are processed. If the database schema uses JSON data types, ensure that the queries are compatible.
   - **Example**: If you are storing JSON in a column, ensure that you use the appropriate JSON functions.
   - **Fix**: Use `JSON_EXTRACT`, `JSON_UNQUOTE`, or similar functions when working with JSON data.

   ```sql
   -- Failing example
   SELECT * FROM NavigationHistory WHERE json_column = '{ "key": "value" }';

   -- Updated example
   SELECT * FROM NavigationHistory WHERE JSON_UNQUOTE(json_column->'$.key') = 'value';
   ```

## Conclusion

The transition from MySQL 5.7 to 8.0 introduces several changes that may cause existing SQL queries in the provided TypeScript code to fail. Developers should review the code for adherence to the new SQL standards, especially focusing on aggregation, data types, null handling, and JSON processing. By implementing the suggested fixes, the application should maintain compatibility with MySQL 8.0.