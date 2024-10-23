# SQL Queries Update Report for Migration from MySQL 5.7 to 8.0

## Overview
The migration from MySQL 5.7 to 8.0 introduces several changes that may affect the execution of SQL queries in the provided TypeScript code. Below is a detailed analysis of the potential issues with the SQL queries present in the code, along with suggested updates to ensure compatibility with MySQL 8.0.

---

## Identified Issues and Solutions

### 1. `CargoQsha.destroy` and `CargoNegotiation.destroy`
#### Description of the Problem:
The use of the `truncate` option with `force: true` may fail in MySQL 8.0 due to foreign key constraints. If the tables have foreign key relationships, the `truncate` operation will not succeed unless the `CASCADE` option is specified.

#### Suggested Update:
Instead of using `truncate`, consider using a `DELETE` statement to remove all records without violating foreign key constraints.

```typescript
// Original Code
await CargoQsha.destroy({
    truncate: true,
    force: true,
});

// Suggested Update
await CargoQsha.destroy({
    where: {},
});
```

---

### 2. Use of `moment().toDate()`
#### Description of the Problem:
The `moment().toDate()` function converts a moment object to a JavaScript Date object. In MySQL 8.0, ensure that the date format is compatible, especially with timezone handling.

#### Suggested Update:
It is advisable to use UTC format or specify the timezone explicitly to avoid discrepancies.

```typescript
// Original Code
open_datetime: moment().toDate(),

// Suggested Update
open_datetime: moment().utc().toDate(),
```

---

### 3. SQL Query in `Cargo.update`
#### Description of the Problem:
The `Cargo.update` function may fail if the `cargo_no` is not indexed or if the column type has changed in MySQL 8.0. Ensure that the `cargo_no` field is indexed for better performance and compatibility.

#### Suggested Update:
Check the database schema for the `Cargo` model to ensure proper indexing and compatibility.

```typescript
// Ensure cargo_no is indexed in the database
// Original Code
await Cargo.update(
    valuesCg,
    {
        where: {
            cargo_no: cargo.cargo_no,
        }
    }
);

// Suggested Update: No code change, ensure indexing in DB
```

---

### 4. Handling of `undefined` Fields
#### Description of the Problem:
In MySQL 8.0, inserting `undefined` values may lead to issues if the corresponding columns do not allow `NULL`. Ensure that the fields can accept `NULL` values or provide default values.

#### Suggested Update:
Modify the `val` object in `genCargoQsha` to ensure compatibility.

```typescript
// Original Code
priority_fare_amount: undefined,

// Suggested Update
priority_fare_amount: null, // or provide a default value
```

---

### 5. Transaction Handling
#### Description of the Problem:
The transaction handling in Sequelize should ensure that it adheres to the latest best practices in MySQL 8.0. Ensure that no uncommitted transactions are left hanging.

#### Suggested Update:
Ensure proper error handling and commit/rollback mechanisms are in place.

```typescript
// Original Code
return sequelize.transaction(async (t: Transaction) => {

// Suggested Update
try {
    await sequelize.transaction(async (t: Transaction) => {
        // Transaction logic
    });
} catch (error) {
    console.error("Transaction failed: ", error);
    throw new ApplicationError(ApplicationError.MSG_TRANSACTION_FAILED);
}
```

---

## Conclusion
The migration from MySQL 5.7 to 8.0 may introduce issues related to foreign key constraints, date handling, and transaction management. By implementing the above updates, the SQL queries in the provided TypeScript code should function correctly in the new database environment. It is also advisable to thoroughly test the modified queries in a staging environment before deploying to production.