# Report on SQL Query Issues After MySQL Upgrade from 5.7 to 8.0

## Overview
The TypeScript code provided interacts with a MySQL database using Sequelize ORM. After upgrading from MySQL version 5.7 to 8.0, certain SQL queries in the code may fail due to changes in SQL syntax, default behaviors, or reserved keywords in the new version. This report identifies the problematic segments and provides solutions to update them.

### Issues Identified

#### 1. `truncate: true` with `force: true` in `destroy` Method
**Problem:**
In MySQL 8.0, using `truncate: true` alongside `force: true` might cause issues if foreign key constraints are present. The `force` option is meant to bypass constraints, but the combination can lead to unexpected behavior.

**Current Code:**
```ts
await TruckQka.destroy({
    truncate: true,
    force: true,
});
```

**Solution:**
If foreign key constraints are present, it's advisable to either drop the constraints before truncating or to use the `destroy` method without `truncate`. You can also use raw SQL for truncating if needed.

**Updated Example:**
```ts
await sequelize.query('SET FOREIGN_KEY_CHECKS = 0;');
await TruckQka.destroy({ where: {}, truncate: true });
await sequelize.query('SET FOREIGN_KEY_CHECKS = 1;');
```

#### 2. Potential Issues with `moment().toDate()`
**Problem:**
While `moment` is generally compatible, MySQL 8.0 has stricter date formats and may require explicit formatting for certain operations.

**Current Code:**
```ts
open_datetime: moment().toDate(),
close_datetime: moment().toDate(),
```

**Solution:**
Ensure that the date format is compatible with MySQL 8.0 by formatting it explicitly.

**Updated Example:**
```ts
open_datetime: moment().format('YYYY-MM-DD HH:mm:ss'),
close_datetime: moment().format('YYYY-MM-DD HH:mm:ss'),
```

#### 3. Reserved Keywords
**Problem:**
MySQL 8.0 introduces new reserved keywords that may conflict with existing column names or table names. If any of the column names such as `status`, `type`, or `amount` are used, they may need to be escaped.

**Current Code:**
```ts
const valuesTd = {
    sales_status: 1,
};
```

**Solution:**
Use backticks to escape reserved keywords.

**Updated Example:**
```ts
const valuesTd = {
    `sales_status`: 1,
};
```

#### 4. Handling of NULL Values
**Problem:**
MySQL 8.0 has stricter handling of NULL values in certain contexts. If there are any queries that assume a NULL value can be inserted without explicit handling, it may lead to errors.

**Current Code:**
```ts
priority_fare_amount: undefined,
```

**Solution:**
Use `null` instead of `undefined` for SQL operations.

**Updated Example:**
```ts
priority_fare_amount: null,
```

### Conclusion
The upgrade from MySQL 5.7 to 8.0 may introduce several issues related to SQL queries in the provided TypeScript code. The solutions proposed above should help in updating the code to ensure compatibility with MySQL 8.0. 

It is also advisable to test each query individually in a development environment to ensure that all potential issues are addressed before deploying the changes to production.