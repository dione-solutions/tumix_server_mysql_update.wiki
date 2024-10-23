# Report on SQL Query Failures After Database Update from MySQL 5.7 to 8.0

## Overview
After the upgrade from MySQL 5.7 to 8.0, several SQL queries in the TypeScript code provided are failing. The new version of MySQL has introduced stricter SQL syntax rules, deprecated certain features, and changed default behaviors which can lead to compatibility issues. Below are the identified queries that may be failing, along with suggested solutions and examples.

---

## 1. Use of `findByPk` with Null Transaction

### Problem
The method `findByPk` is called with `{ transaction: null }`. In MySQL 8.0, using a null transaction may result in unexpected behavior or errors.

### Suggested Fix
Use the default transaction if not provided explicitly. Remove `transaction: null` from the query options.

### Example
**Current Code:**
```ts
const office = await Office.findByPk(session.office_no, { transaction: null });
```

**Updated Code:**
```ts
const office = await Office.findByPk(session.office_no);
```

---

## 2. Handling of Dates and Timezone

### Problem
MySQL 8.0 has introduced stricter checks on handling date and time formats. If the date is not in the expected format, it may lead to errors.

### Suggested Fix
Ensure all date manipulations are properly formatted and that timezone settings are handled consistently.

### Example
**Current Code:**
```ts
moment(rj.base_date).format("YYYY-MM-DD")
```

**Updated Code:**
```ts
moment(rj.base_date).utc().format("YYYY-MM-DD")
```

---

## 3. Deprecated SQL Modes

### Problem
MySQL 8.0 has changed the default SQL modes which may affect how queries are executed. For example, strict mode can cause queries to fail if they try to insert invalid data.

### Suggested Fix
Review the SQL modes and adjust the queries accordingly. You may need to set the SQL mode explicitly in your database connection settings.

### Example
**Current Database Connection (might be missing):**
```ts
const sequelize = new Sequelize('database', 'username', 'password', {
    host: 'localhost',
    dialect: 'mysql',
});
```

**Updated Code (set SQL mode):**
```ts
const sequelize = new Sequelize('database', 'username', 'password', {
    host: 'localhost',
    dialect: 'mysql',
    dialectOptions: {
        // Set SQL modes to avoid compatibility issues.
        sqlMode: 'STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION'
    }
});
```

---

## 4. Changes in JSON Handling

### Problem
MySQL 8.0 has improved JSON support, but it also means that previously valid JSON queries may now fail due to stricter validation.

### Suggested Fix
Ensure that JSON data is validated before being sent to the database. Use appropriate JSON functions for querying.

### Example
**Current Code:**
```ts
const organizationCheck = await OrganizationCheckUtil.organizationCheck(session.office_no, session.user_no, rj.organization_nos, rj.driver_nos, moment(rj.base_date).format("YYYY-MM-DD"));
```

**Updated Code (ensure JSON validity):**
```ts
const organizationNos = Array.isArray(rj.organization_nos) ? rj.organization_nos : JSON.parse(rj.organization_nos);
const driverNos = Array.isArray(rj.driver_nos) ? rj.driver_nos : JSON.parse(rj.driver_nos);

const organizationCheck = await OrganizationCheckUtil.organizationCheck(session.office_no, session.user_no, organizationNos, driverNos, moment(rj.base_date).utc().format("YYYY-MM-DD"));
```

---

## 5. Transaction Handling

### Problem
The way transactions are handled may lead to issues with uncommitted transactions if errors occur. 

### Suggested Fix
Ensure that transactions are properly committed or rolled back in case of errors.

### Example
**Current Code:**
```ts
const result = await sequelize.transaction(async (tran: Transaction) => {
    // some operations
});
```

**Updated Code:**
```ts
let result;
try {
    result = await sequelize.transaction(async (tran: Transaction) => {
        // some operations
    });
} catch (err) {
    console.error('Transaction failed:', err);
    throw err; // or handle accordingly
}
```

---

## Conclusion
The above modifications are recommended to ensure compatibility with MySQL 8.0. Each identified issue has been addressed with a proposed solution, and examples have been provided for clarity. It is crucial to thoroughly test the application after making these changes to ensure that all functionality remains intact and that the application can operate smoothly with the updated database version.