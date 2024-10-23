# Report on SQL Query Failures After Database Update from MySQL 5.7 to 8.0

## Overview
After the update from MySQL 5.7 to 8.0, several SQL queries in the provided TypeScript code may fail due to changes in SQL syntax, reserved keywords, or stricter validation rules introduced in the new version. Below, we identify potential issues in the SQL logic and provide guidance on how to fix them.

## Identified Issues

### 1. Use of Reserved Keywords
**Problem:** 
In MySQL 8.0, certain terms that were previously allowed as identifiers may now be considered reserved keywords. If any of the fields used in the `where` clause or the `create` method match reserved keywords, it could lead to SQL syntax errors.

**Mocked Example:**
If `office_no`, `supplier_no`, or any other field names are reserved keywords in MySQL 8.0, the following query may fail:
```sql
SELECT * FROM truck_number_setting_input_history WHERE office_no = ?;
```

**Fix:** 
Enclose the identifiers in backticks to ensure they are treated as identifiers:
```ts
const result = await TruckNumberSettingInputHistory.findOne({
    where: {
        [`office_no`]: history.office_no,
        [`supplier_no`]: history.supplier_no,
        [`carry_supplier_name`]: history.carry_supplier_name,
        [`truck_number`]: history.truck_number,
        [`driver_name`]: history.driver_name,
        [`driver_tel`]: history.driver_tel,
    }
});
```

### 2. Strict SQL Modes
**Problem:** 
MySQL 8.0 has introduced strict SQL modes that enforce stricter validation on data types and formats. If any of the data being inserted does not conform to the expected format or type, the query will fail.

**Mocked Example:**
If `driver_tel` is expected to be a numeric type but is being passed as a string:
```sql
INSERT INTO truck_number_setting_input_history (office_no, supplier_no, carry_supplier_name, truck_number, driver_name, driver_tel) VALUES (?, ?, ?, ?, ?, '123-456-7890');
```

**Fix:** 
Ensure that all data types match the schema defined in the database. Validate and transform inputs before executing the query:
```ts
const driverTel = history.driver_tel.replace(/[^0-9]/g, ''); // Remove non-numeric characters
return TruckNumberSettingInputHistory.create({
    office_no: history.office_no,
    supplier_no: history.supplier_no,
    carry_supplier_name: history.carry_supplier_name,
    truck_number: history.truck_number,
    driver_name: history.driver_name,
    driver_tel: driverTel, // Ensure it's in the correct format
}, { transaction: transaction });
```

### 3. Default Character Set and Collation
**Problem:** 
MySQL 8.0 defaults to `utf8mb4` character set which may cause issues if the application is not handling encoding properly.

**Mocked Example:**
Inserting a string that contains characters outside of the `latin1` character set may lead to an error:
```sql
INSERT INTO truck_number_setting_input_history (carry_supplier_name) VALUES ('Supplier Name with Emoji 😊');
```

**Fix:** 
Ensure the application handles `utf8mb4` properly. If the database is set to `utf8mb4`, ensure your application is also configured to support this character set.

```ts
// Ensure Sequelize is configured with utf8mb4
const sequelize = new Sequelize('database', 'username', 'password', {
    host: 'localhost',
    dialect: 'mysql',
    dialectOptions: {
        charset: 'utf8mb4',
    }
});
```

## Conclusion
After updating from MySQL 5.7 to 8.0, it is crucial to review and potentially modify the SQL queries in the TypeScript code to ensure compatibility with the new version. The adjustments include wrapping identifiers in backticks, validating and transforming input data types, and ensuring proper character set handling. Following these recommendations will help prevent SQL errors and ensure smooth operation of the application with the updated database.