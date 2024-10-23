# SQL Query Update Report for DispatchChipController

## Overview

After upgrading from MySQL version 5.7 to version 8.0, several SQL queries in the `DispatchChipController` class may fail due to changes in SQL syntax, reserved keywords, or default behaviors. The following report outlines the problematic queries, the reasons for their failure, and the recommended updates.

---

## 1. **Usage of Reserved Keywords**

### Problem
In MySQL 8.0, certain keywords that were previously allowed as identifiers without backticks may now cause syntax errors. For instance, `user`, `order`, and `select` are reserved keywords.

### Example
```sql
await FilterInfo.findAll({ where: {custom_filter_no: filterNo, user_no:{[Op.not]: null}} })
```

### Solution
Wrap reserved keywords in backticks to avoid conflicts.

### Updated Query
```ts
await FilterInfo.findAll({ where: {custom_filter_no: filterNo, `user_no`:{[Op.not]: null}} })
```

---

## 2. **Changes in Default NULL Handling**

### Problem
MySQL 8.0 has stricter handling of NULL values. Queries that implicitly assume the presence of data might fail if the data is not found.

### Example
```ts
if (write_data[0].l_truck_number_setting_no != null) {
```

### Solution
Check if `write_data` is an empty array before trying to access its elements to prevent runtime errors.

### Updated Query
```ts
if (write_data.length > 0 && write_data[0].l_truck_number_setting_no != null) {
```

---

## 3. **Implicit Type Conversions**

### Problem
MySQL 8.0 has improved type checking and may throw errors on implicit type conversions that were previously allowed.

### Example
```sql
const cargoInfo = await DispatchChipUtil.checkCargoInfoOnTimeline( TimelineNo, tran )
```

### Solution
Ensure that types are explicitly converted where necessary, particularly when comparing or filtering data in SQL queries.

### Updated Query
```ts
const cargoInfo = await DispatchChipUtil.checkCargoInfoOnTimeline(Number(TimelineNo), tran);
```

---

## 4. **Transaction Handling Changes**

### Problem
MySQL 8.0 may have different behavior regarding transactions, especially when nested transactions are involved.

### Example
```ts
await sequelize.transaction(async (tran: Transaction) => { ... })
```

### Solution
Ensure that the transaction is properly committed or rolled back, and check for any errors in the transaction block.

### Updated Query
```ts
const mainProcess = await sequelize.transaction(async (tran: Transaction) => {
  try {
    // Your existing logic...
  } catch (error) {
    await tran.rollback();
    throw error;
  }
});
```

---

## 5. **JSON Handling Changes**

### Problem
MySQL 8.0 has introduced new JSON functions and may handle existing JSON queries differently.

### Example
```ts
const cargoInfo = await DispatchChipUtil.checkSellCargoChipInfo( ChipNo, tran )
```

### Solution
If the data is stored as JSON, use the new JSON functions for querying.

### Updated Query
```ts
const cargoInfo = await DispatchChipUtil.checkSellCargoChipInfo(JSON.stringify(ChipNo), tran);
```

---

## Conclusion

The upgrade from MySQL 5.7 to 8.0 necessitates careful review and potential modification of existing SQL queries to ensure compatibility. The outlined changes address common issues encountered with reserved keywords, NULL handling, type conversions, transaction management, and JSON handling. 

Testing each query after implementation is critical to ensure that they function as expected in the new database environment.