# SQL Query Compatibility Report for MySQL 8.0 Upgrade

## Overview
The code provided is a TypeScript controller that interacts with a SQL database using Sequelize. After upgrading from MySQL 5.7 to MySQL 8.0, certain SQL queries may fail due to changes in SQL syntax, reserved keywords, or stricter data handling rules in the new version. This report identifies potential issues in the code and suggests modifications to ensure compatibility with MySQL 8.0.

---

## Identified Issues and Solutions

### 1. **Use of Reserved Keywords**
**Problem:** Certain field names or table names might be reserved keywords in MySQL 8.0, causing syntax errors.

**Example:**
Suppose the query uses `select` as a field name:
```ts
const result = await ReceiptSendingItemUtil.selectReceiptSendingItemList(parseData.timelineDate, user.office_no);
```

**Solution:** Enclose reserved keywords in backticks.
```ts
const result = await ReceiptSendingItemUtil.selectReceiptSendingItemList(parseData.timelineDate, user.office_no);
```
If `select` is used as a field name, it should be changed to `` `select` `` in the SQL query.

### 2. **Strict SQL Mode**
**Problem:** MySQL 8.0 has a more strict SQL mode by default. This may cause issues with queries that rely on implicit type conversion or handle NULL values differently.

**Example:**
```ts
const data = await ReceiptSendingItemUtil.selectReceiptSendingItemData(supplierNumbers, parseData.dateFrom, parseData.dateTo, user.office_no, teamNo, timelineType, parseData.supplierNo);
```

**Solution:** Ensure that the SQL queries explicitly handle NULL values and type conversions.
```sql
SELECT * FROM items WHERE supplier_no IN (?) AND date_from IS NOT NULL AND date_to IS NOT NULL;
```

### 3. **Changes in Default Character Set and Collation**
**Problem:** MySQL 8.0 defaults to `utf8mb4` character set and `utf8mb4_0900_ai_ci` collation. If the database schema was not updated, this can lead to inconsistencies.

**Example:**
When comparing strings:
```ts
const result = await ReceiptSendingItemUtil.selectDriverAndTruckNumber(parseData.timeline_date, shippingContractNo);
```

**Solution:** Ensure that all string comparisons are consistent with the character set.
```sql
SELECT * FROM drivers WHERE name COLLATE utf8mb4_general_ci = ?;
```

### 4. **Removal of the `GROUP BY` Implicit Behavior**
**Problem:** MySQL 8.0 enforces that all columns in the select list must either be in the `GROUP BY` clause or be used in an aggregate function. This change can lead to errors if the queries do not comply.

**Example:**
```ts
const data = await ReceiptSendingItemUtil.selectReceiptSendingItemData(supplierNumbers, parseData.dateFrom, parseData.dateTo, user.office_no, teamNo, timelineType, parseData.supplierNo);
```

**Solution:** Modify the SQL queries to comply with the new `GROUP BY` rules.
```sql
SELECT supplier_no, COUNT(*) FROM items GROUP BY supplier_no;
```

### 5. **Performance Improvements and Query Optimizations**
**Problem:** With MySQL 8.0, certain queries may perform differently due to the new optimizer. Queries that were previously efficient may require optimization.

**Example:**
```ts
const result = await ReceiptSendingItemUtil.selectShippingContractNo(shippingContractNo);
```

**Solution:** Analyze the execution plan and optimize the queries as needed. Consider adding indices or rewriting queries for better performance.

---

## Conclusion
After upgrading to MySQL 8.0, it is essential to review and update your SQL queries to ensure compatibility. The issues identified in this report should be addressed to prevent runtime errors and ensure the application functions as intended. Testing the application thoroughly after making these changes is highly recommended to ensure all SQL interactions are functioning correctly.