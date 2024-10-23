# SQL Query Update Report for Migration from MySQL 5.7 to 8.0

## Introduction
In migrating from MySQL 5.7 to 8.0, several SQL queries within the `supplier-register-file-import.util.ts` file may encounter issues due to changes in SQL syntax, reserved keywords, or stricter SQL modes. This report identifies the problematic queries and provides guidance on how to fix them.

---

## 1. Use of `$` for Variable Binding

### Problem
In the `batchSupplierImportHistory` method, the SQL query uses `$userNo` for variable binding. MySQL 8.0 has changed its handling of named parameters, and the `$` syntax may cause issues.

### Current Code
```sql
WHERE
    bf.created_user_no = $userNo
```

### Suggested Update
Change the variable binding to use `:parameterName` syntax, which is standard in many ORM libraries.

### Updated Code
```sql
WHERE
    bf.created_user_no = :userNo
```

### Mocked Example
Before:
```sql
sequelize.query(sql, {
    type: QueryTypes.SELECT,
    bind: {
        userNo: userNo
    },
    transaction: t
});
```
After:
```sql
sequelize.query(sql, {
    type: QueryTypes.SELECT,
    replacements: {
        userNo: userNo
    },
    transaction: t
});
```

---

## 2. Handling of Reserved Keywords

### Problem
In the `saveBatchFiles` method, the model `BatchFiles` may have fields that are reserved keywords in MySQL 8.0, leading to unexpected behavior or errors.

### Current Code
```ts
await createValues.save({ transaction: tran });
```

### Suggested Update
Ensure that any reserved keywords (like `order`, `select`, etc.) used as column names are enclosed in backticks.

### Mocked Example
Before:
```ts
await createValues.save({ transaction: tran });
```
After:
```ts
await createValues.save({ transaction: tran, fields: ['`file_name`', '`process_status`'] });
```

---

## 3. Changes in Default SQL Modes

### Problem
MySQL 8.0 has stricter default SQL modes than 5.7, which may cause queries to fail if they violate these new rules (e.g., strict mode might reject invalid data types).

### Current Code
```ts
const batchFileNo = createValues.batch_file_no;
```

### Suggested Update
Before performing operations, ensure that the values being saved conform to the expected types and formats.

### Mocked Example
Before:
```ts
const batchFileNo = createValues.batch_file_no;
```
After:
```ts
if (!createValues.batch_file_no) {
    throw new ApplicationError("Batch file number is invalid");
}
const batchFileNo = createValues.batch_file_no;
```

---

## 4. Changes in Date Handling

### Problem
MySQL 8.0 has introduced changes in date and time functions, which may affect queries that manipulate dates.

### Current Code
```sql
AND ( o.stop_date > now() OR o.stop_date IS NULL )
```

### Suggested Update
Use the new `CURRENT_TIMESTAMP()` function for better compatibility.

### Updated Code
```sql
AND ( o.stop_date > CURRENT_TIMESTAMP() OR o.stop_date IS NULL )
```

### Mocked Example
Before:
```sql
AND ( o.stop_date > now() OR o.stop_date IS NULL )
```
After:
```sql
AND ( o.stop_date > CURRENT_TIMESTAMP() OR o.stop_date IS NULL )
```

---

## Summary
The migration from MySQL 5.7 to 8.0 introduces several adjustments in the SQL syntax and behavior that can lead to query failures. By updating the variable binding syntax, enclosing reserved keywords in backticks, adhering to stricter SQL modes, and adapting to changes in date handling, the code can be made compatible with the new MySQL version. 

Careful testing should be conducted following these updates to ensure that all functionalities work as expected in the new environment.