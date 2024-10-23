# SQL Query Migration Report for TypeScript Code

## Overview

This report identifies SQL queries within the TypeScript code that are likely to fail due to the upgrade from MySQL version 5.7 to 8.0. The changes in SQL syntax, default behaviors, and strict SQL modes in MySQL 8.0 can lead to failures in existing queries. Each section outlines the specific issue, provides a mocked example, and suggests necessary modifications.

## Identified Issues and Fixes

### 1. JSON Parsing

**Problem:**
In MySQL 8.0, the handling of JSON data types has become stricter. If any JSON parsing fails due to unexpected formats, the code might throw an error.

**Code Segment:**
```ts
if (req.body.requestJson) {
    parseData = JSON.parse(req.body.requestJson);
}
```

**Mocked Example:**
If `req.body.requestJson` is malformed, it will throw a `SyntaxError`.

**Solution:**
Wrap the JSON parsing in a try-catch block to handle potential errors gracefully.

```ts
try {
    if (req.body.requestJson) {
        parseData = JSON.parse(req.body.requestJson);
    }
} catch (error) {
    return res.status(400).send({ result: false, message: "Invalid JSON format" });
}
```

### 2. `findByPk` with Non-Existent Primary Key

**Problem:**
If the primary key does not exist in the database, a call to `findByPk` will return `null`, which may not be handled correctly in the subsequent logic.

**Code Segment:**
```ts
const newNego = await CargoNegotiation.findByPk(resultNego.cargo_negotiation_no, { transaction: t });
```

**Mocked Example:**
If `resultNego.cargo_negotiation_no` does not exist, `newNego` will be `null`.

**Solution:**
Add a check for `null` before proceeding.

```ts
if (!newNego) {
    throw new Error("Negotiation not found");
}
```

### 3. Use of `transaction.rollback()`

**Problem:**
In MySQL 8.0, using `transaction.rollback()` explicitly may not be necessary if an error is thrown. It might lead to unhandled promise rejections.

**Code Segment:**
```ts
t.rollback();
```

**Mocked Example:**
If an error occurs, this line may lead to an unhandled promise rejection.

**Solution:**
Remove explicit rollbacks and let Sequelize handle it automatically when the transaction is exited due to an error.

```ts
catch(e) {
    console.trace('ApplicationErrorStackTrace');
    console.dir(e);
    // Rollback is handled automatically by Sequelize
    var edata = {
        result: false,
        message: e.message
    };
    return res.send(edata);
}
```

### 4. Changes in SQL Modes

**Problem:**
MySQL 8.0 has more strict SQL modes, which may reject queries that previously worked in 5.7. For instance, inserting NULL into non-nullable fields or failing to provide required fields can lead to errors.

**Code Segment:**
```ts
const cargoNegotiation = new CargoNegotiation();
cargoNegotiation.cargo_qsha_no = cargoNego.cargo_qsha_no;
// Other properties...
const resultNego = await cargoNegotiation.save({ transaction: t });
```

**Mocked Example:**
If `cargoNego.cargo_qsha_no` is `null`, the save operation will fail.

**Solution:**
Ensure that all required fields are present before saving the object.

```ts
if (!cargoNego.cargo_qsha_no) {
    throw new Error("cargo_qsha_no is required");
}
```

### 5. Date Handling

**Problem:**
The way dates are handled in MySQL 8.0 might differ, especially with the introduction of new data types and stricter validation. Using moment.js without validation might lead to issues.

**Code Segment:**
```ts
const diff = moment(cargoQsha.close_datetime).diff(moment(cargoQsha.open_datetime), 'm');
```

**Mocked Example:**
If `close_datetime` or `open_datetime` is invalid, it may lead to unexpected results.

**Solution:**
Validate the date fields before performing operations on them.

```ts
if (!moment(cargoQsha.open_datetime).isValid() || !moment(cargoQsha.close_datetime).isValid()) {
    throw new Error("Invalid date format");
}
```

## Conclusion

Upgrading to MySQL 8.0 introduces several changes that can affect existing SQL queries in the TypeScript application. The identified issues and their proposed solutions should help ensure compatibility with the new database version. By implementing these changes, the application can avoid common pitfalls associated with the upgrade and maintain robust functionality.