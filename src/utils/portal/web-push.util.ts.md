# SQL Compatibility Report: Migration from MySQL 5.7 to 8.0

## Overview
After the upgrade from MySQL 5.7 to 8.0, some SQL queries in the TypeScript code provided have started to fail. This report identifies the problematic queries and suggests necessary updates to ensure compatibility with the new database version.

---

## 1. Use of `findOne` with `where` clause

### Problem
In several instances, the code uses `findOne` with a `where` clause that may cause issues due to stricter type checks in MySQL 8.0. Specifically, the use of `null` or undefined values may lead to unexpected behavior.

### Example
```typescript
const cargoNegotiation = await CargoNegotiation.findOne({ where: { cargo_negotiation_no: info.negotiationNo } });
```

### Suggested Update
Ensure that the `negotiationNo` is always defined and of the correct type. If `negotiationNo` can be `null`, consider using a conditional check.

#### Updated Code
```typescript
if (info.negotiationNo != null) {
    const cargoNegotiation = await CargoNegotiation.findOne({ where: { cargo_negotiation_no: info.negotiationNo } });
}
```

---

## 2. Handling of `undefined` or `null` values in queries

### Problem
MySQL 8.0 has more stringent checks for `undefined` or `null` values in queries. This can lead to SQL errors when trying to match against these values.

### Example
```typescript
const supplierUserControl = await SupplierUserControl.findOne({
    where: {
        mail_address: info.mailAddress
    }
});
```

### Suggested Update
Add a null-check for `info.mailAddress` before making the database call.

#### Updated Code
```typescript
if (info.mailAddress) {
    const supplierUserControl = await SupplierUserControl.findOne({
        where: {
            mail_address: info.mailAddress
        }
    });
}
```

---

## 3. Implicitly casting types in SQL queries

### Problem
MySQL 8.0 has stricter type handling, and implicit conversions that worked in 5.7 may fail in 8.0.

### Example
```typescript
await SupplierUserControl.update({
    web_token: info.webToken,
}, {
    where: {
        supplier_user_control_no: info.supplierUserControlNo
    }
});
```

### Suggested Update
Ensure that the types match exactly what is expected in the database schema. If `supplierUserControlNo` may not be of the correct type, ensure it is cast appropriately.

#### Updated Code
```typescript
await SupplierUserControl.update({
    web_token: info.webToken,
}, {
    where: {
        supplier_user_control_no: Number(info.supplierUserControlNo)
    }
});
```

---

## 4. Use of `null` in `update` statements

### Problem
In MySQL 8.0, setting a field to `null` when it was previously a non-nullable column may generate an error.

### Example
```typescript
await SupplierUserControl.update({
    mail_ng_flag: 1,
    web_token: null,
}, {
    where: {
        supplier_user_control_no: info.supplierUserControlNo
    }
});
```

### Suggested Update
Check if `web_token` can be null and handle its update conditionally.

#### Updated Code
```typescript
const updateData = {
    mail_ng_flag: 1,
};
if (info.webToken === null) {
    updateData.web_token = null; // Only include if it is allowed
}
await SupplierUserControl.update(updateData, {
    where: {
        supplier_user_control_no: info.supplierUserControlNo
    }
});
```

---

## Conclusion
The migration from MySQL 5.7 to 8.0 introduces stricter type checks and handling of `null` values. The suggested updates above should help ensure that the SQL queries work correctly in the new database environment. Testing each query after making these changes is crucial to ensure that everything functions as intended.