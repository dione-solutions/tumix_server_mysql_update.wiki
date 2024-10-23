# SQL Query Migration Report for TypeScript Code

This report identifies SQL queries in the TypeScript code that may fail after migrating from MySQL version 5.7 to 8.0 and provides solutions for fixing them.

## 1. **Date Formatting in `getModificationHistory`**
### Problem
The SQL function `DATE_FORMAT` is used to format the `updatedAt` field. In MySQL 8.0, there are stricter checks on the format and usage of SQL functions, which may lead to errors if the format string is not properly defined.

### Example
```sql
sequelize.fn('DATE_FORMAT', sequelize.col('HrModificationHistory.updatedAt'), sequelize.literal("'%Y/%m/%d %H:%i:%S'"))
```

### Solution
Change the usage of `sequelize.literal` to `sequelize.fn` to avoid potential issues with string literal handling.

### Updated Code
```ts
[sequelize.fn('DATE_FORMAT', sequelize.col('HrModificationHistory.updatedAt'), '%Y/%m/%d %H:%i:%S'), 'updatedAt']
```

---

## 2. **Use of `TRIM` and `CONCAT` in `getModificationHistory`**
### Problem
Using `TRIM` and `CONCAT` in the same query may cause syntax issues in MySQL 8.0. It’s best to ensure that the syntax is compatible with stricter parsing.

### Example
```sql
sequelize.fn('TRIM', sequelize.fn('CONCAT', sequelize.col('user.last_name'), '　', sequelize.col('user.first_name')))
```

### Solution
Ensure proper nesting and avoid unnecessary wrapping. The use of `TRIM` can be simplified if there are no leading/trailing spaces.

### Updated Code
```ts
sequelize.fn('CONCAT', sequelize.col('user.last_name'), '　', sequelize.col('user.first_name'))
```

---

## 3. **Transaction Handling in `getMonthlySchedule36` and `getRefMonthlySchedule36List`**
### Problem
In MySQL 8.0, the enforcement of transaction handling may be stricter. The `transaction` option is set to `null`, which might lead to unexpected behavior.

### Example
```ts
transaction: null
```

### Solution
Remove the `transaction` option or ensure it is correctly passed when needed. This may require passing the `tran` parameter from the caller.

### Updated Code
```ts
transaction: tran
```

---

## 4. **Use of `paranoid` in Queries**
### Problem
The `paranoid` option is used to specify soft deletes. If the model's configuration does not align with the handling of soft deletes in MySQL 8.0, it could lead to unexpected results.

### Example
```ts
paranoid: true,
```

### Solution
Ensure that the model is configured correctly for soft deletes and only use `paranoid` when necessary. If not needed, remove the option.

### Updated Code
```ts
// Remove paranoid option if not required
```

---

## Conclusion
The migration from MySQL 5.7 to 8.0 can introduce stricter SQL syntax and handling. The identified issues and proposed solutions should help ensure that the TypeScript code functions correctly with the updated database version. Testing each modified query in the new environment is recommended to ensure compatibility and correctness.