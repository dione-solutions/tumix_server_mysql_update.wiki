# SQL Query Update Report for TypeScript Code

## Overview
After upgrading from SQL version 5.7 to 8.0, certain SQL queries in the TypeScript code may fail due to changes in SQL syntax and behavior. Below is a detailed report on the identified issues and recommended fixes for each problematic SQL query.

### 1. JSON Data Type Handling

**Problem:**  
In MySQL 8.0, there are stricter rules regarding JSON data types. If any of the queries are trying to insert or update JSON fields without proper formatting, they may fail.

**Example Query:**
```ts
let result = await DispatchDeckUtil.getSetDeckDriver(SessionInfo.office_no, tran);
```

**Update:**
Ensure that any JSON fields are properly formatted before being sent to the database. Use `JSON.stringify()` when inserting or updating JSON data.

**Mocked Example:**
```ts
let jsonData = { key: "value" };
await DispatchDeckUtil.insertData(JSON.stringify(jsonData), tran);
```

### 2. `GROUP BY` Behavior

**Problem:**  
MySQL 8.0 has stricter `ONLY_FULL_GROUP_BY` mode enabled by default. This means that all non-aggregated columns in the `SELECT` list must be included in the `GROUP BY` clause.

**Example Query:**
```sql
let result = await sequelize.query(`
  SELECT driver_no, COUNT(*) as total
  FROM drivers
  GROUP BY driver_no
`);
```

**Update:**
Make sure all selected columns that are not aggregated are included in the `GROUP BY` clause.

**Mocked Example:**
```sql
let result = await sequelize.query(`
  SELECT driver_no, office_no, COUNT(*) as total
  FROM drivers
  GROUP BY driver_no, office_no
`);
```

### 3. String Comparison with NULL

**Problem:**  
In MySQL 8.0, comparing strings with `NULL` may yield unexpected results. Ensure that all comparisons handle `NULL` values appropriately.

**Example Query:**
```ts
const truckCarryData = await DispatchDeckUtil.selectTruckNumberSettingByTruck(timeline[i]['shipping_request_no'], timeLineleInfo, tran);
if (truckCarryData['truck_number_setting_no'] != null) {
```

**Update:**
Use `IS NOT NULL` for comparisons instead of `!= null`.

**Mocked Example:**
```ts
if (truckCarryData['truck_number_setting_no'] IS NOT NULL) {
```

### 4. Use of `LIMIT` with `OFFSET`

**Problem:**  
The behavior of `LIMIT` and `OFFSET` has changed slightly in MySQL 8.0. Using `LIMIT` without an `ORDER BY` clause may lead to unpredictable results.

**Example Query:**
```ts
let result = await sequelize.query(`
  SELECT * FROM trucks LIMIT 10 OFFSET 5
`);
```

**Update:**
Always include an `ORDER BY` clause when using `LIMIT` and `OFFSET`.

**Mocked Example:**
```ts
let result = await sequelize.query(`
  SELECT * FROM trucks ORDER BY truck_no LIMIT 10 OFFSET 5
`);
```

### 5. Deprecation of Certain Functions

**Problem:**  
Some functions may be deprecated in MySQL 8.0. For example, `PASSWORD()` is deprecated and should not be used for hashing passwords.

**Example Query:**
```sql
let hashedPassword = await sequelize.query(`
  SELECT PASSWORD('myPassword')
`);
```

**Update:**
Use a secure hashing algorithm such as `bcrypt` or `argon2` instead of relying on MySQL functions.

**Mocked Example:**
```ts
const bcrypt = require('bcrypt');
let hashedPassword = await bcrypt.hash('myPassword', 10);
```

### Conclusion
Updating the SQL queries in your TypeScript code to comply with MySQL 8.0 is essential for maintaining functionality. This report outlines the changes needed for each identified query issue, ensuring compatibility with the new database version. Be sure to thoroughly test each query after making the recommended updates.