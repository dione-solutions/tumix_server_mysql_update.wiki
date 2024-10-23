# SQL Migration Report: gen_cargos.ts

## Overview
This report identifies SQL queries in the `gen_cargos.ts` file that may fail due to the migration from MySQL version 5.7 to 8.0. Each section outlines the problematic SQL logic, describes the issue, and presents a mocked example of how to update the query to be compatible with MySQL 8.0.

## Issues Identified

### 1. `truncate` with `force` Flag
**Problem:**
The `truncate` operation with the `force` flag may raise issues in MySQL 8.0 if foreign keys are involved. MySQL 8.0 enforces stricter foreign key constraints, which may prevent truncation of tables that have dependencies.

**Example:**
```ts
await Cargo.destroy({
    truncate: true,
    force: true,
});
```

**Solution:**
Instead of using `truncate`, consider using `delete` which respects foreign key constraints:
```ts
await Cargo.destroy({
    where: {},
    individualHooks: true,
});
```

### 2. Implicit Data Type Conversion
**Problem:**
Implicit type conversions may lead to errors when comparing different data types. MySQL 8.0 is stricter in type handling, which may result in unexpected behavior or errors.

**Example:**
```ts
const truckTypeRes = await TruckTypeMaster.findAll({
    where: {
        dimmed_flag: 0
    }
});
```

If `dimmed_flag` is a string in the database, this could fail.

**Solution:**
Ensure type consistency by explicitly converting types in queries:
```ts
const truckTypeRes = await TruckTypeMaster.findAll({
    where: {
        dimmed_flag: sequelize.literal('CAST(dimmed_flag AS UNSIGNED) = 0')
    }
});
```

### 3. Use of `moment` for Date Handling
**Problem:**
Using the `moment` library for date manipulation may lead to timezone-related issues in MySQL 8.0, especially if the server and application are in different time zones.

**Example:**
```ts
start_datetime: moment(ct1.load_date).startOf('day'),
```

**Solution:**
Use native JavaScript Date objects or Sequelize's built-in methods to ensure compatibility with MySQL:
```ts
start_datetime: new Date(ct1.load_date.setHours(0, 0, 0, 0)),
```

### 4. Random Number Generation Logic
**Problem:**
If random number generation logic relies on MySQL's random function, it may differ in behavior or performance in MySQL 8.0.

**Example:**
```ts
const supplierNo = Util.takeRandomArray(supps);
```

**Solution:**
Ensure that random selections are handled in the application layer rather than relying on SQL:
```ts
const supplierNo = supps[Math.floor(Math.random() * supps.length)];
```

### 5. Use of `undefined` in Object Properties
**Problem:**
Using `undefined` for object properties may lead to unexpected behavior in MySQL 8.0, particularly if those fields are defined as NOT NULL.

**Example:**
```ts
const val = {
    request_supplier_no: supplierNo,
    request_office_no: undefined,
    ...
};
```

**Solution:**
Remove properties that are `undefined` or set them explicitly to `null` if the database allows it:
```ts
const val = {
    request_supplier_no: supplierNo,
    request_office_no: null,
    ...
};
```

## Conclusion
Updating the SQL queries and logic in the `gen_cargos.ts` file is essential to ensure compatibility with MySQL 8.0. The suggested modifications focus on making the code robust against stricter type checks, foreign key constraints, and ensuring consistent data handling. Testing the updated queries thoroughly in a staging environment is recommended before deploying them to production.