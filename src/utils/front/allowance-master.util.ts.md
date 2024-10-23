# SQL Query Migration Report for MySQL 8.0

## Overview

The provided TypeScript code interacts with a MySQL database using Sequelize ORM. After migrating from MySQL version 5.7 to 8.0, several SQL queries may fail due to changes in SQL syntax, reserved keywords, and stricter SQL modes. This report identifies the failing queries and provides solutions to update them for compatibility with MySQL 8.0.

---

## Identified Issues and Solutions

### 1. Parameter Binding Syntax
#### Problem:
In the `select` method and other raw SQL queries, the code uses the `$parameterName` syntax for binding parameters. MySQL 8.0 does not support this syntax in raw queries when using Sequelize.

#### Example of Failing Query:
```sql
where office_no = $officeNo
```

#### Updated Query:
Change the parameter binding syntax to `:parameterName`.

```sql
where office_no = :office_no
```

### 2. Use of `isnull` Function
#### Problem:
The `isnull` function is not available in MySQL 8.0 as a standalone function. Instead, the `IFNULL()` function should be used.

#### Example of Failing Query:
```sql
order by sequelize.fn('isnull', sequelize.col('sort_no')),
```

#### Updated Query:
Change `isnull` to `IFNULL`.

```sql
order by IFNULL(sort_no, 9999999),
```

### 3. Handling of `deletedAt` Column
#### Problem:
The `deletedAt` column is being checked for null values. Ensure that the `deletedAt` column is indexed if frequently queried, as performance may degrade in larger datasets.

#### Example of Failing Query:
```sql
and deletedAt is null 
```

#### Updated Query:
No syntax change, but ensure an index on `deletedAt`.

### 4. Use of `ELT` and `FIELD` Function
#### Problem:
The usage of `ELT` and `FIELD` may not fail but can lead to performance issues in MySQL 8.0 with large datasets.

#### Example of Failing Query:
```sql
col_order = ELT(FIELD(allowance_no, :allowanceNos), :colOrders)
```

#### Updated Query:
Consider using a CASE statement for better performance.

```sql
col_order = CASE 
    WHEN allowance_no = :allowanceNo1 THEN :colOrder1
    WHEN allowance_no = :allowanceNo2 THEN :colOrder2
    ...
END
```

### 5. Transaction Management
#### Problem:
Ensure that transactions are properly managed, especially with the new strict SQL modes in MySQL 8.0. Improper transaction handling can lead to unexpected behavior.

#### Example of Failing Query:
```ts
transaction: t
```

#### Updated Query:
No syntax change, but ensure that all queries are wrapped in transactions where necessary.

---

## Summary of Changes
1. Change `$parameterName` to `:parameterName` for binding parameters in raw queries.
2. Replace `isnull` with `IFNULL` in order clauses.
3. Check for proper indexing on `deletedAt`.
4. Consider using a CASE statement instead of `ELT` and `FIELD` for better performance.
5. Ensure proper transaction management throughout the code.

---

## Conclusion
By implementing the changes outlined in this report, the SQL queries in the TypeScript code should function correctly with MySQL 8.0, ensuring compatibility and improving performance. It is recommended to thoroughly test each query after making these updates to confirm their correct functionality.