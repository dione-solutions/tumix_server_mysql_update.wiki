# SQL Compatibility Report for TypeScript Code after MySQL Upgrade

## Overview
After upgrading from MySQL 5.7 to 8.0, several SQL queries in the TypeScript code may fail due to changes in SQL syntax, default behaviors, and deprecated features. This report identifies potential issues and provides recommendations on how to update the queries accordingly.

## Issues Identified

### 1. **Reserved Keywords**
MySQL 8.0 introduced new reserved keywords that may conflict with existing table or column names in your database. If any identifiers such as `explanation`, `result`, or `delete` are used as column names or table names, they may cause syntax errors.

#### **Example Issue**
If `delete` is used as a column name, the following query may fail:

```sql
SELECT delete FROM ittenko_settings WHERE office_no = :officeNo;
```

#### **Solution**
Use backticks to escape the identifier:

```sql
SELECT `delete` FROM ittenko_settings WHERE office_no = :officeNo;
```

### 2. **Changes in Default SQL Modes**
MySQL 8.0 has stricter SQL modes by default, such as `STRICT_TRANS_TABLES`. This means that operations that would have succeeded in 5.7 may now throw errors if they violate data integrity rules.

#### **Example Issue**
If you try to insert a null value in a non-nullable column:

```sql
INSERT INTO ittenko_settings (company_id) VALUES (NULL);
```

#### **Solution**
Ensure that all required fields are provided with valid values, or adjust the database schema to allow nulls where appropriate.

### 3. **Removal of Certain Functions**
Some functions that were available in 5.7 have been deprecated or removed in 8.0. Check if any utility functions used in your code are affected.

#### **Example Issue**
If using a function that was deprecated, such as `PASSWORD()`, it may fail:

```sql
SELECT PASSWORD('my_password');
```

#### **Solution**
Use the recommended alternative, e.g., `SHA2()`:

```sql
SELECT SHA2('my_password', 256);
```

### 4. **JSON Handling Improvements**
MySQL 8.0 has improved handling of JSON data types. If your code relies on JSON functions, ensure they are compatible with the new version.

#### **Example Issue**
Using `JSON_SEARCH()` in an unexpected way might lead to errors:

```sql
SELECT JSON_SEARCH(data, 'one', 'value') FROM my_table;
```

#### **Solution**
Review the function parameters and ensure they are used as documented in the MySQL 8.0 reference.

### 5. **Transaction Handling**
Ensure that transactions are properly managed. In the provided code, there is a call to `tran.rollback()`, but it may not be necessary since the transaction will automatically rollback if an error occurs during the transaction block.

#### **Solution**
Remove explicit rollback calls if not needed:

```typescript
catch (e) {
    console.trace('ApplicationErrorStackTrace');
    console.dir(e);
    throw e; // let the transaction handle the rollback
}
```

## Conclusion
After upgrading from MySQL 5.7 to 8.0, it is crucial to review and test your SQL queries to ensure compatibility. The issues identified in this report should serve as a guide to help you modify your existing queries to align with the new database version. Always refer to the official MySQL documentation for the most accurate information regarding changes and improvements in SQL syntax and behavior.