# SQL Compatibility Report: Upgrading from MySQL 5.7 to 8.0

## Overview

After upgrading from MySQL 5.7 to 8.0, several SQL queries in the TypeScript code may fail due to deprecated features, stricter SQL modes, or changes in behavior. This report outlines potential issues in the provided code and suggests modifications to ensure compatibility with MySQL 8.0.

## Identified Issues and Suggested Fixes

### 1. Use of `now()` in Conditions

#### Problem
In MySQL 8.0, the behavior of using `now()` in conditions might lead to unexpected results due to stricter SQL modes. Using `now()` directly in a query can cause issues if the system time changes or if the server is under heavy load.

#### Example of Failing Query
```sql
where (u.deletedAt > now() or u.deletedAt is null)
```

#### Suggested Fix
Use `CURRENT_TIMESTAMP` instead, which is more consistent and recommended in MySQL 8.0. 

#### Updated Query
```sql
where (u.deletedAt > CURRENT_TIMESTAMP or u.deletedAt is null)
```

### 2. Implicit Casting and Type Handling

#### Problem
MySQL 8.0 has stricter type handling and may throw errors when implicit type casting occurs. Queries that rely on implicit conversions may need to be explicitly defined.

#### Example of Failing Query
```sql
and (s.deletedAt > now() or s.deletedAt is null)
```

#### Suggested Fix
Ensure that the types are explicitly defined to avoid issues with type handling.

#### Updated Query
```sql
and (s.deletedAt > CURRENT_TIMESTAMP or s.deletedAt is null)
```

### 3. Handling of `LIMIT` with Named Parameters

#### Problem
The use of named parameters for `LIMIT` might not work as expected in MySQL 8.0 if the SQL mode is set to `ONLY_FULL_GROUP_BY`.

#### Example of Failing Query
```sql
limit :offset , :limit
```

#### Suggested Fix
Use `?` placeholders instead of named parameters for `LIMIT` to ensure compatibility.

#### Updated Query
```sql
limit ?, ?
```

### 4. Use of `ifnull()`

#### Problem
The `ifnull()` function may not behave as expected in cases where the parameters are of different types. This can lead to type mismatch issues.

#### Example of Failing Query
```sql
ifnull(n.priority_fare_amount, 0) + ifnull(n.priority_charge_amount, 0)
```

#### Suggested Fix
Ensure that both parameters are of the same type, or use `COALESCE()` which is more robust.

#### Updated Query
```sql
COALESCE(n.priority_fare_amount, 0) + COALESCE(n.priority_charge_amount, 0)
```

### 5. Use of `UNION` without `ALL`

#### Problem
Using `UNION` without `ALL` may cause performance issues and unexpected results if the datasets are large.

#### Example of Failing Query
```sql
union 
```

#### Suggested Fix
Consider using `UNION ALL` if duplicate rows are acceptable, as this improves performance.

#### Updated Query
```sql
UNION ALL
```

### 6. Handling of `deletedAt` Fields

#### Problem
The logic checking for `deletedAt` with `now()` might lead to inconsistencies due to timing issues.

#### Example of Failing Query
```sql
and (cnn1.deletedAt > now() or cnn1.deletedAt is null)
```

#### Suggested Fix
Replace `now()` with `CURRENT_TIMESTAMP` for consistency.

#### Updated Query
```sql
and (cnn1.deletedAt > CURRENT_TIMESTAMP or cnn1.deletedAt is null)
```

## Conclusion

These modifications should address the compatibility issues arising from the upgrade to MySQL 8.0. By implementing the suggested changes, the SQL queries in the TypeScript codebase should function correctly without errors. It is recommended to thoroughly test each query after making these adjustments to ensure expected behavior and performance.