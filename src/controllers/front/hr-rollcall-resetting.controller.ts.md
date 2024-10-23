# SQL Compatibility Report for Migration from MySQL 5.7 to 8.0

## Overview
After upgrading a MySQL database from version 5.7 to 8.0, some SQL queries in the TypeScript code may fail due to changes in the SQL syntax, reserved keywords, and other compatibility issues introduced in the newer version. Below is a detailed report identifying the problematic segments, the nature of the issues, and suggested updates.

---

## 1. Use of `DATE_FORMAT` with `sequelize.literal`

### Problem
The existing code uses `sequelize.literal` with `DATE_FORMAT` in queries. In MySQL 8.0, using `literal` in a way that involves string formatting may lead to errors if the format string is mismanaged.

#### Example
```ts
[sequelize.fn('DATE_FORMAT', sequelize.col('cal_date'), sequelize.literal("'%Y/%m/%d'")), 'driving_date']
```

### Suggested Update
Ensure that the format string is correctly passed as a string without using `literal`. Instead, directly pass the string format.

#### Updated Code
```ts
[sequelize.fn('DATE_FORMAT', sequelize.col('cal_date'), '%Y/%m/%d'), 'driving_date']
```

---

## 2. Using `sequelize.col` in `ON` Clauses

### Problem
Using `sequelize.col` in the `ON` clause is valid, but MySQL 8.0 has stricter rules about column references in join conditions. This can lead to ambiguity if column names are not unique across tables.

#### Example
```ts
on: {
    driver_no: { [Op.in]: driverNumbers }
}
```

### Suggested Update
Make sure to fully qualify column names in the `ON` clause to prevent ambiguity.

#### Updated Code
```ts
on: {
    'd.driver_no': { [Op.in]: driverNumbers }
}
```

---

## 3. Implicit Casting Issues

### Problem
MySQL 8.0 has enhanced its type validation and may throw errors on implicit casts that were previously allowed. This is particularly common when dealing with date formats.

#### Example
```ts
driving_date: {
    [Op.gte]: moment(rollcallDateFrom).subtract(7, 'days').format('YYYY/MM/DD'),
    [Op.lte]: moment(rollcallDateTo).add(7, 'days').format('YYYY/MM/DD'),
}
```

### Suggested Update
Ensure that the dates are explicitly converted to the correct type. Use `moment` to format dates properly.

#### Updated Code
```ts
driving_date: {
    [Op.gte]: moment(rollcallDateFrom).subtract(7, 'days').toDate(),
    [Op.lte]: moment(rollcallDateTo).add(7, 'days').toDate(),
}
```

---

## 4. Reserved Keywords

### Problem
Some identifiers may conflict with new reserved keywords in MySQL 8.0. For instance, if any identifiers are named after newly reserved keywords, it will lead to syntax errors.

### Suggested Update
Check for identifiers that may conflict with reserved keywords and wrap them in backticks.

#### Example
If "order" or "select" is used as a column name, update it as follows:
```ts
`order`
```

---

## 5. Changes in JSON Functions

### Problem
If the code utilizes JSON functions, ensure that it complies with the new standards in MySQL 8.0. For instance, JSON data types may require stricter handling and indexing.

### Suggested Update
Review any JSON-related queries to ensure they are compliant with MySQL 8.0 standards.

#### Example
If using JSON functions, ensure they are correctly referenced:
```ts
JSON_UNQUOTE(JSON_EXTRACT(column_name, '$.key'))
```

---

## Conclusion
The migration from MySQL 5.7 to 8.0 requires careful consideration of SQL syntax and logic changes. The above segments of the TypeScript code should be reviewed and updated to ensure compatibility with the new version. Testing after each change is crucial to confirm that the queries perform as expected.