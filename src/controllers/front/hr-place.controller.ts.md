# SQL Migration Report: Update for MySQL 8.0 Compatibility

## Overview
The provided TypeScript code interacts with a MySQL database, and it was designed for version 5.7. After upgrading to MySQL 8.0, several SQL queries may fail due to changes in the database's behavior, syntax, or reserved keywords. This report identifies potential failing queries, explains the issues, and provides updated examples to ensure compatibility with MySQL 8.0.

---

## 1. Use of Reserved Keywords
### Problem
In MySQL 8.0, certain words that were previously allowed as identifiers without quotes are now reserved keywords. Using them as column or table names without proper quoting can lead to syntax errors.

### Example
- **Old Code:**
```sql
await DriveRecBase.findOne({ where: { driving_no: driving_no }, transaction: null });
```
- **Issue:** If `driving_no` is a reserved keyword in MySQL 8.0, this will throw an error.

### Solution
Use backticks to quote the identifier.
- **Updated Code:**
```sql
await DriveRecBase.findOne({ where: { `driving_no`: driving_no }, transaction: null });
```

---

## 2. Changes in Default SQL Modes
### Problem
MySQL 8.0 has stricter default SQL modes that may enforce more rigorous checks on data types and nullability. This can lead to errors if the application assumes certain behaviors from the database.

### Example
- **Old Code:**
```sql
const result = await DriveRecPlaceUtil.selectAllowances(session.office_no);
```
- **Issue:** If `session.office_no` is `null` or an unexpected value, it may cause unexpected behavior or errors due to stricter checks.

### Solution
Ensure that values passed to queries are valid and handle potential nulls.
- **Updated Code:**
```ts
if (!session.office_no) {
    throw new ApplicationError('Invalid office number');
}
const result = await DriveRecPlaceUtil.selectAllowances(session.office_no);
```

---

## 3. Change in JSON Handling
### Problem
MySQL 8.0 has improved support for JSON data types but also introduced changes in how JSON functions work. If the application uses JSON data types, queries may fail if they rely on deprecated functions.

### Example
- **Old Code:**
```sql
const jsonData = JSON.parse(req.body.requestJson);
```
- **Issue:** If `requestJson` is not a valid JSON string, this can throw an error.

### Solution
Use a try-catch block to handle JSON parsing errors gracefully.
- **Updated Code:**
```ts
let parseData;
try {
    parseData = JSON.parse(req.body.requestJson);
} catch (e) {
    throw new ApplicationError('Invalid JSON format');
}
```

---

## 4. Changes in Date and Time Functions
### Problem
MySQL 8.0 has introduced new date and time functions that may lead to discrepancies if the application relies on older functions.

### Example
- **Old Code:**
```sql
const startDateTime = driveRecBase ? driveRecBase.start_datetime : null;
```
- **Issue:** If `start_datetime` is formatted differently in MySQL 8.0, it may lead to incorrect data types.

### Solution
Ensure that the date and time formats align with MySQL 8.0 standards.
- **Updated Code:**
```ts
const startDateTime = driveRecBase ? moment(driveRecBase.start_datetime).toDate() : null;
```

---

## 5. Transaction Handling Changes
### Problem
MySQL 8.0 has introduced changes in the way transactions are handled, especially concerning isolation levels and locking mechanisms.

### Example
- **Old Code:**
```ts
await sequelize.transaction(async (tran: Transaction) => {
    // SQL operations
});
```
- **Issue:** If the transaction fails due to locking issues, the error handling may need to be more robust.

### Solution
Update the error handling to account for transaction-specific errors.
- **Updated Code:**
```ts
try {
    await sequelize.transaction(async (tran: Transaction) => {
        // SQL operations
    });
} catch (err) {
    if (err.name === 'SequelizeDatabaseError') {
        // Handle specific database errors
    }
    throw new ApplicationError('Transaction failed');
}
```

---

## Conclusion
The migration from MySQL 5.7 to 8.0 requires careful consideration of reserved keywords, stricter SQL modes, JSON handling, date and time functions, and transaction management. By addressing these issues as outlined above, the application will be better equipped to function correctly with MySQL 8.0 and beyond. Proper testing and validation should follow these changes to ensure seamless operation.