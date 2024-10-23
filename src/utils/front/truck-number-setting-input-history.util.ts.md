# Report on SQL Query Failures After Database Update from MySQL 5.7 to 8.0

## Overview

After the update from MySQL 5.7 to 8.0, several SQL queries in the provided TypeScript code may fail due to changes in SQL syntax, reserved keywords, or stricter validation rules introduced in the new version. Below, we will identify the failing segments of the code, describe the issues, and provide updated examples to ensure compatibility with MySQL 8.0.

## Identified Issues and Fixes

### 1. Use of Reserved Keywords

#### Problem
In MySQL 8.0, the use of certain keywords as column names can lead to errors if they conflict with reserved keywords. For example, if any of the column names such as `office_no`, `supplier_no`, `carry_supplier_name`, `truck_number`, `driver_name`, or `driver_tel` conflict with new reserved keywords introduced in MySQL 8.0, it could cause the query to fail.

#### Example of a Failing Query
```sql
SELECT * FROM truck_number_setting_input_history WHERE office_no = '123';
```

#### Updated Query
If `office_no` or any other field name is a reserved keyword, it should be enclosed in backticks to avoid conflicts:
```sql
SELECT * FROM `truck_number_setting_input_history` WHERE `office_no` = '123';
```

### 2. Strict SQL Mode

#### Problem
MySQL 8.0 has a stricter SQL mode by default, which may lead to issues with queries that do not conform to the new standards. For example, attempting to insert NULL values into non-nullable columns without explicit handling could lead to errors.

#### Example of a Failing Insert Query
```ts
return TruckNumberSettingInputHistory.create({
    office_no: history.office_no,
    supplier_no: history.supplier_no,
    carry_supplier_name: history.carry_supplier_name,
    truck_number: history.truck_number,
    driver_name: history.driver_name,
    driver_tel: history.driver_tel,
}, { transaction: transaction });
```

#### Updated Insert Query
Ensure that you handle potential NULL values or add default values to non-nullable fields:
```ts
return TruckNumberSettingInputHistory.create({
    office_no: history.office_no || 'default_value', // Set defaults appropriately
    supplier_no: history.supplier_no || 'default_value',
    carry_supplier_name: history.carry_supplier_name || 'default_value',
    truck_number: history.truck_number || 'default_value',
    driver_name: history.driver_name || 'default_value',
    driver_tel: history.driver_tel || 'default_value',
}, { transaction: transaction });
```

### 3. Changes in JSON Support

#### Problem
MySQL 8.0 has enhanced support for JSON data types, and queries that rely on JSON fields may behave differently. If the `TruckNumberSettingInputHistory` model contains any JSON fields, ensure that you are using the correct syntax.

#### Example of a Failing JSON Query
```sql
SELECT * FROM truck_number_setting_input_history WHERE json_field = '{"key": "value"}';
```

#### Updated Query
Use the JSON functions to properly query JSON fields:
```sql
SELECT * FROM truck_number_setting_input_history WHERE JSON_UNQUOTE(json_field->'$.key') = 'value';
```

## Conclusion

To ensure compatibility with MySQL 8.0, it is essential to review and update the SQL queries in the codebase. This includes:

- Enclosing reserved keywords in backticks.
- Handling NULL values appropriately in insertions.
- Utilizing the enhanced JSON functionalities correctly.

By making these adjustments, the code should function correctly with MySQL 8.0 and avoid the common pitfalls associated with the upgrade.