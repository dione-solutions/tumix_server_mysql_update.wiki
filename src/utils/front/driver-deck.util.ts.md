# SQL Query Migration Report for MySQL 8.0 Upgrade

This report outlines the SQL queries in the provided TypeScript code that are likely to fail after the upgrade from MySQL 5.7 to 8.0. Each section details the specific query, the issue encountered, and a suggested solution.

## 1. Use of `NOW()` and `IS NULL` in `WHERE` Clauses

### Problem
In MySQL 8.0, the use of `NOW()` in queries may lead to unexpected behavior due to changes in how the server handles time zones and datetime functions. Additionally, using `IS NULL` checks on deletedAt fields may not be as efficient as using `COALESCE`.

### Example
```sql
WHERE (d.deletedAt IS NULL OR d.deletedAt > NOW())
```

### Solution
Replace `NOW()` with `CURRENT_TIMESTAMP` and consider using `COALESCE` to handle NULL values effectively.

#### Updated Query
```sql
WHERE (d.deletedAt IS NULL OR d.deletedAt > CURRENT_TIMESTAMP)
```

## 2. Use of `IFNULL` Function

### Problem
The `IFNULL` function is still supported, but its usage can lead to confusion, especially when working with nested calls. MySQL 8.0 introduces the `COALESCE` function, which is more versatile and can handle multiple arguments.

### Example
```sql
IFNULL(IFNULL(so.corporation_name, sp.corporation_name), o.corporation_name) AS driver_corporation_name_1
```

### Solution
Replace nested `IFNULL` with `COALESCE`.

#### Updated Query
```sql
COALESCE(so.corporation_name, sp.corporation_name, o.corporation_name) AS driver_corporation_name_1
```

## 3. The Use of `LEFT OUTER JOIN` with `IS NOT NULL`

### Problem
MySQL 8.0's optimizer may handle `JOIN` conditions differently, which can lead to performance issues when using `IS NOT NULL` checks on joined tables.

### Example
```sql
LEFT OUTER JOIN truck tr ON de.truck_no = tr.truck_no AND dr.driver_no IS NOT NULL
```

### Solution
Remove the `IS NOT NULL` check from the `JOIN` condition and instead filter it in the `WHERE` clause.

#### Updated Query
```sql
LEFT OUTER JOIN truck tr ON de.truck_no = tr.truck_no
WHERE dr.driver_no IS NOT NULL
```

## 4. Use of `SET` in `UPDATE` Statements

### Problem
The syntax for `UPDATE` statements remains largely unchanged, but it is essential to ensure that the `SET` clause is correctly formatted to avoid ambiguity.

### Example
```sql
SET deletedAt = NOW(), updated_user_no = $login_user_no
```

### Solution
Ensure you are using `CURRENT_TIMESTAMP` and check for any potential issues with the syntax.

#### Updated Query
```sql
SET deletedAt = CURRENT_TIMESTAMP, updated_user_no = $login_user_no
```

## 5. Handling of Transactions

### Problem
Transactions in MySQL 8.0 may behave differently, especially if there are changes in isolation levels or locking mechanisms.

### Solution
Review transaction management in the Sequelize ORM to ensure it adheres to the latest best practices and is not affected by the upgrade.

### Example
Ensure that all transaction calls are properly awaited and handled.

#### Updated Example
```ts
await sequelize.transaction(async (t) => {
  // Your transaction logic here
});
```

## Summary

The upgrade from MySQL 5.7 to 8.0 may introduce several issues related to SQL syntax and function usage. The provided solutions aim to address these problems, ensuring the application functions correctly in the new environment. It is recommended to thoroughly test the updated queries in a staging environment before deploying them to production.