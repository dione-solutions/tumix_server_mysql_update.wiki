# SQL Query Migration Report for TypeScript Code

## Overview
This report identifies SQL queries within the TypeScript code that may fail due to updates in the SQL database from version 5.7 to 8.0. The changes in MySQL 8.0 can affect query performance, syntax, and behavior, particularly with respect to reserved keywords, default settings, and stricter SQL modes.

### Identified Issues and Solutions

1. **Reserved Keywords**
   - **Problem**: In MySQL 8.0, certain words that were previously allowed as identifiers may now be reserved keywords. If any of the column names, table names, or aliases used in the queries match these reserved keywords, it can lead to syntax errors.
   - **Solution**: Always quote identifiers using backticks (`` ` ``) to avoid conflicts with reserved keywords.

   **Example**:
   ```sql
   // Original Query
   const res = await IttenkoSetting.findAll({
       where: {
           office_no: session.office_no
       }
   });

   // Updated Query
   const res = await IttenkoSetting.findAll({
       where: {
           `office_no`: session.office_no
       }
   });
   ```

2. **Strict SQL Modes**
   - **Problem**: MySQL 8.0 has stricter SQL modes by default. This may affect queries that rely on implicit data type conversions or allow null values where they are now disallowed.
   - **Solution**: Ensure that all data types are explicitly defined and that null checks are performed before executing queries.

   **Example**:
   ```ts
   // Original Code
   const result = await DigitachoManagementUtil.getLaborRegulations(tran, session.office_no);
   
   // Updated Code with Null Check
   const officeNo = session.office_no || 0; // Default to 0 if null
   const result = await DigitachoManagementUtil.getLaborRegulations(tran, officeNo);
   ```

3. **Changes in JSON Handling**
   - **Problem**: MySQL 8.0 has improved support for JSON data types, which may affect how JSON data is queried or manipulated. If any queries involve JSON fields, they should be reviewed.
   - **Solution**: Utilize the updated JSON functions in MySQL 8.0 for better performance and reliability.

   **Example**:
   ```sql
   // Original Query
   const res = await sequelize.query(`SELECT * FROM table WHERE json_column = '${condition.jsonData}'`);

   // Updated Query
   const res = await sequelize.query(`SELECT * FROM table WHERE JSON_UNQUOTE(json_column) = '${condition.jsonData}'`);
   ```

4. **Default Character Set Changes**
   - **Problem**: MySQL 8.0 uses `utf8mb4` as the default character set, which can affect string comparisons and sorting.
   - **Solution**: Ensure that all string comparisons consider the character set. If necessary, explicitly define the character set in the database schema or queries.

   **Example**:
   ```sql
   // Original Query
   const result = await sequelize.query(`SELECT * FROM users WHERE username = '${username}'`);

   // Updated Query
   const result = await sequelize.query(`SELECT * FROM users WHERE username COLLATE utf8mb4_unicode_ci = '${username}'`);
   ```

5. **Deprecation of Certain Functions**
   - **Problem**: Some functions and features may have been deprecated in MySQL 8.0. It's essential to check the usage of such functions in the code.
   - **Solution**: Replace deprecated functions with their recommended alternatives.

   **Example**:
   ```sql
   // Original Query
   const result = await sequelize.query(`SELECT COUNT(*) FROM table GROUP BY column HAVING COUNT(*) > 1`);

   // Updated Query
   const result = await sequelize.query(`SELECT column, COUNT(*) as count FROM table GROUP BY column HAVING count > 1`);
   ```

### Conclusion
The transition from MySQL 5.7 to 8.0 introduces several changes that can affect query execution and behavior. It is crucial to review all SQL statements to ensure compatibility with the new version. The examples provided should serve as a guide for updating the queries effectively.

#### Next Steps
- Review the entire codebase for any SQL statements that may be affected by the changes outlined above.
- Test each updated query in a staging environment using MySQL 8.0 to verify that they execute correctly and return expected results.