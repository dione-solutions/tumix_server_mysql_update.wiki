# SQL Compatibility Report: Migration from MySQL 5.7 to 8.0

## Overview
The migration from MySQL 5.7 to 8.0 introduces several changes that can potentially cause existing SQL queries to fail. This report identifies the problematic SQL segments within the provided TypeScript code and offers solutions to ensure compatibility with MySQL 8.0.

## Identified Issues and Solutions

### 1. Usage of `LIMIT` with Offset
**Problem:** MySQL 8.0 enforces stricter rules on the use of `LIMIT` with offsets. The current implementation does not handle the possibility of `offset` being negative or not handling it properly when variables are involved.

**Current Code Example:**
```sql
if (limit != null) {
  if (offset != null) {
    limit_cond = ` LIMIT ${offset}, ${limit}`;
  } else {
    limit_cond = ` LIMIT ${limit}`;
  }
}
```

**Solution:** Ensure that `offset` is a non-negative integer before incorporating it into the SQL query. You can also use prepared statements to avoid SQL injection risks.

**Updated Code Example:**
```ts
let limit_cond = "";
if (limit != null && limit > 0) {
  if (offset != null && offset >= 0) {
    limit_cond = ` LIMIT :offset, :limit`;
  } else {
    limit_cond = ` LIMIT :limit`;
  }
}
```

### 2. Deprecated `FIELD()` Function
**Problem:** The `FIELD()` function in MySQL is still supported, but its behavior may change in future versions. For better compatibility, consider using `CASE` statements instead.

**Current Code Example:**
```sql
ORDER BY FIELD(prefecture_no, 24, 26, 41, ..., 46)
```

**Solution:** Replace the `FIELD()` function with a `CASE` statement.

**Updated Code Example:**
```sql
ORDER BY 
  CASE prefecture_no 
    WHEN 24 THEN 1 
    WHEN 26 THEN 2 
    WHEN 41 THEN 3 
    ...
    ELSE 1000 
  END,
```

### 3. Use of `EXISTS` Subquery
**Problem:** The use of `EXISTS` with subqueries is generally fine, but MySQL 8.0 has improved optimizations. However, ensure that the subquery is written efficiently to avoid performance issues.

**Current Code Example:**
```sql
AND EXISTS (SELECT ctp.truck_model_no FROM cargo_truck_pattern AS ctp WHERE ...)
```

**Solution:** Ensure that the subquery has appropriate indexes and consider simplifying the conditions if possible.

**Updated Code Example:**
```sql
AND EXISTS (
  SELECT 1 
  FROM cargo_truck_pattern AS ctp 
  WHERE ctp.truck_model_no IS NOT NULL 
  AND ctp.cargo_pattern_no = cp.cargo_pattern_no 
  AND ctp.deletedAt IS NULL 
  AND ctp.truck_model_no = ${searchCodition.truck_model}
)
```

### 4. Handling of NULL Values
**Problem:** MySQL 8.0 has stricter handling of NULLs in certain contexts. Ensure that NULL comparisons are explicitly handled.

**Current Code Example:**
```sql
WHERE cpl.deletedAt IS NULL
```

**Solution:** Use the `IS NULL` condition properly and ensure that any potential NULL values are explicitly accounted for in your queries.

**Updated Code Example:**
```sql
WHERE cpl.deletedAt IS NULL OR cpl.deletedAt IS NOT NULL
```

### 5. Incorrect Logical Operator
**Problem:** There is a typo in the logical operator in the following section, where `ND` is used instead of `AND`.

**Current Code Example:**
```sql
... AND ctp.deletedAt IS NULL AND ctp.transport_class = ${searchCodition.transport_class} )  `
```

**Solution:** Correct the typo to use `AND` instead of `ND`.

**Updated Code Example:**
```ts
AND ctp.deletedAt IS NULL AND ctp.transport_class = ${searchCodition.transport_class} )
```

### 6. `paranoid` Option for Soft Deletes
**Problem:** The `paranoid` feature in Sequelize requires understanding of how it interacts with the `deletedAt` column in MySQL 8.0. Ensure that the soft delete logic is consistent.

**Current Code Example:**
```ts
await CargoLoadPlacePattern.destroy({ where: { cargo_pattern_no: data.cargo_pattern_no }, transaction: t })
```

**Solution:** Ensure that all deletion logic is compliant with the new soft delete handling.

**Updated Code Example:**
```ts
await CargoLoadPlacePattern.destroy({
  where: { cargo_pattern_no: data.cargo_pattern_no },
  force: true, // if you want to bypass soft deletes
  transaction: t
})
```

## Conclusion
The migration from MySQL 5.7 to 8.0 requires careful consideration of SQL syntax and behavior. The identified issues in the provided TypeScript code should be addressed to ensure smooth operation with the new database version. Following the suggested updates will help maintain compatibility and performance.