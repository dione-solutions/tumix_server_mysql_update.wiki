# Report on SQL Query Failures After Database Update from MySQL 5.7 to 8.0

## Overview

In the provided TypeScript code, certain SQL queries are failing due to changes in MySQL behavior and syntax between versions 5.7 and 8.0. This report identifies the problematic queries and provides recommendations for updating them to ensure compatibility with MySQL 8.0.

## Issues Identified

### 1. Use of Bind Parameters in Raw SQL Queries

**Current Code:**
```ts
const sql = `
select
    daily_work_no,
    office_no,
    name,
    date_format( work_start_time, '%H:%i' ) work_start_time,
    ...
where
    office_no = $officeNo
    and deletedAt IS NULL
order by name
`;
```

**Problem:**
In MySQL 8.0, the use of `$variableName` for bind parameters is not supported. Instead, the `?` placeholder should be used.

**Mocked Example:**
```sql
where
    office_no = ?
    and deletedAt IS NULL
```

**Updated Code:**
```ts
const sql = `
select
    daily_work_no,
    office_no,
    name,
    date_format( work_start_time, '%H:%i' ) work_start_time,
    ...
where
    office_no = ?
    and deletedAt IS NULL
order by name
`;
sequelize.query(sql, {
    type: QueryTypes.SELECT,
    replacements: [officeNo], // use replacements instead of bind
}).then(result => {
    return resolve(result);
});
```

### 2. Deprecated Features or Syntax

**Current Code:**
```ts
DailyWork.update(values, {
    where: {
        daily_work_no: DailyWorkNo,
        office_no: session.office_no
    },
    transaction: t
})
```

**Problem:**
While the `update` method is still valid, it’s essential to ensure that the SQL generated does not use any deprecated features. If any of the fields in `values` are using old data types or functions, they need to be updated.

**Mocked Example:**
If you were using a deprecated function or data type in the values being passed, you would need to review the Sequelize and MySQL documentation for alternatives.

**Updated Code:**
Make sure the `values` being passed are compatible with MySQL 8.0. You may need to validate or transform data types accordingly.

### 3. Transaction Handling

**Current Code:**
```ts
return new Promise((resolve, reject) => {
    DailyWork.create(values, {
        transaction: t
    })
```

**Problem:**
The transaction handling method remains the same, but ensuring that the transaction has been properly initiated and committed is crucial. If the transaction handling has changed in your application, you may need to verify that the Sequelize version is compatible and supports the current transaction method.

**Mocked Example:**
No direct SQL change, but ensure the transaction is initiated properly.
```ts
const t = await sequelize.transaction();
// Use 't' in the create, update, delete methods
```

### 4. Null Handling in Queries

**Current Code:**
```sql
and deletedAt IS NULL
```

**Problem:**
Ensure that the handling of NULL values aligns with the behavior of MySQL 8.0. If there are any changes in how NULL values are treated in your application logic, those should be addressed.

**Updated Code:**
No direct SQL change, but validate logic around NULL checks.

## Conclusion

The identified queries primarily suffer from issues related to bind parameters and potential deprecated features. The recommended changes include switching to `?` placeholders for parameters, ensuring all data types and functions used are compatible with MySQL 8.0, and validating transaction handling. After making these updates, thorough testing should be conducted to confirm that the application behaves as expected with the new database version.