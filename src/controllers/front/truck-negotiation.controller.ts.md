# SQL Migration Report: Update from MySQL 5.7 to 8.0

## Overview
This report identifies SQL queries in the provided TypeScript code that may fail due to changes in MySQL from version 5.7 to 8.0. The updates will ensure that the application remains functional with the new database version.

## Identified Issues

### 1. **Handling of `updatedAt` Timestamps**
**Problem:**  
In MySQL 8.0, the handling of timestamp fields may be stricter, especially if default values are not explicitly defined. The code is using `updatedAt` without ensuring that it is properly formatted as a timestamp.

**Mocked Example:**
```ts
updatedAt: now
```
**Update:**  
Make sure that `now` is a proper Date object or a formatted string that MySQL can interpret correctly. Use `new Date().toISOString()` for consistent formatting.
```ts
updatedAt: new Date().toISOString()
```

### 2. **Use of `null` in `UPDATE` Statement**
**Problem:**  
In MySQL 8.0, using `null` in an `UPDATE` statement may lead to issues if strict SQL mode is enabled. Specifically, setting fields to `null` without properly handling them can cause errors.

**Mocked Example:**
```ts
show_cargo_no: null,
show_cargo_text: null
```
**Update:**  
Instead of directly assigning `null`, ensure that the fields are optional or use the `sequelize` method to handle null values more gracefully.
```ts
show_cargo_no: Sequelize.NULL,
show_cargo_text: Sequelize.NULL
```

### 3. **Optimistic Locking with `updatedAt`**
**Problem:**  
The method of checking `updatedAt` timestamps for optimistic locking could fail if the timestamps are not in the expected format or if they are not being correctly compared.

**Mocked Example:**
```ts
if (nego.updatedAt.getTime() == updatedTimeStamp) { ... }
```
**Update:**  
Use `getTime()` on a Date object derived from the timestamp instead of directly comparing it with the raw value.
```ts
if (new Date(nego.updatedAt).getTime() === updatedTimeStamp) { ... }
```

### 4. **SQL Modes in MySQL 8.0**
**Problem:**  
MySQL 8.0 comes with stricter SQL modes by default, which can affect how queries are executed. For example, modes like `STRICT_TRANS_TABLES` can cause inserts/updates to fail if data types do not match.

**Mocked Example:**
```ts
await TruckNegotiation.create({...})
```
**Update:**  
Ensure all fields being inserted or updated match the expected data types defined in the model. Consider validating input data before executing the queries.

### 5. **Deprecation of Certain SQL Functions**
**Problem:**  
Some functions or behaviors may have been deprecated in MySQL 8.0. For example, the use of certain string functions or handling of JSON data may differ.

**Mocked Example:**
```sql
SELECT JSON_EXTRACT(data, '$.key') FROM table;
```
**Update:**  
Review all SQL functions used in the application and check for any deprecations or changes in behavior. Update the function calls as necessary to use the new or recommended alternatives.

## Conclusion
The migration from MySQL 5.7 to 8.0 necessitates careful attention to how SQL queries are constructed and executed within the TypeScript application. By addressing the identified issues, the application can maintain its functionality and ensure seamless performance with the updated database version.