# SQL Query Update Report for Migration from MySQL 5.7 to 8.0

## Overview

The code provided contains SQL queries that may be affected by the upgrade from MySQL version 5.7 to 8.0. This report identifies potential issues with the SQL queries, explains the problems, and offers solutions to ensure compatibility with the new version.

## Identified Issues and Solutions

### 1. Use of `GROUP_CONCAT` with `ORDER BY` and `SEPARATOR`

#### Problem
In MySQL 8.0, the behavior of `GROUP_CONCAT` with `ORDER BY` and `SEPARATOR` has been tightened. If not used correctly, it may throw an error or not work as expected.

#### Example
```sql
GROUP_CONCAT(catclp.address ORDER BY catclp.load_sort_no ASC SEPARATOR '、')
```

#### Solution
Ensure that the `ORDER BY` clause is placed correctly within the `GROUP_CONCAT` function. The current usage is correct, but if you encounter issues, consider simplifying the query or using a subquery to ensure the order is maintained.

#### Mocked Example
```sql
SELECT 
    clp.cargo_no,
    GROUP_CONCAT(clp.address ORDER BY clp.load_sort_no ASC SEPARATOR '、') AS address
FROM cargo_load_place AS clp
WHERE clp.cargo_no IN (:cargoNos)
GROUP BY clp.cargo_no;
```

### 2. Handling of NULL Values

#### Problem
MySQL 8.0 has stricter handling of NULL values. Using conditions that do not properly account for NULL may lead to unexpected results or errors.

#### Example
```sql
IF(clp.address_4 IS NULL or clp.address_4 = "", "", CONCAT(" ", clp.address_4))
```

#### Solution
Instead of using `IF`, consider using `COALESCE` or `NULLIF` to handle NULL values more effectively.

#### Mocked Example
```sql
COALESCE(CONCAT(" ", clp.address_4), '')
```

### 3. `JOIN` with `NULL` Checks

#### Problem
The use of `LEFT OUTER JOIN` with checks for `NULL` values may lead to issues if not handled properly, particularly in complex queries.

#### Example
```sql
LEFT OUTER JOIN shipping_contract AS sc1 ON sc1.agreement_no = a.agreement_no AND sc1.cut_shipping_contract_no IS NULL AND sc1.deletedAt IS NULL
```

#### Solution
Ensure that all conditions in the `JOIN` clauses are valid and make sure that `deletedAt` checks are consistent across all tables.

#### Mocked Example
```sql
LEFT JOIN shipping_contract AS sc1 ON sc1.agreement_no = a.agreement_no 
WHERE sc1.deletedAt IS NULL
```

### 4. `IN` Clause with Empty Arrays

#### Problem
When using the `IN` clause with an empty array, MySQL 8.0 may behave differently than 5.7. An empty `IN` clause can lead to unexpected results.

#### Example
```sql
AND a.request_supplier_no in (:requestSupplierNo)
```

#### Solution
Check if `requestSupplierNo` is empty before adding this condition to the `WHERE` clause. If it's empty, consider removing the condition or handling it differently.

#### Mocked Example
```ts
if (requestSupplierNo.length > 0) {
    sql += ` AND a.request_supplier_no IN (:requestSupplierNo)`;
}
```

### 5. Use of `IFNULL` and `COALESCE`

#### Problem
While both `IFNULL` and `COALESCE` are available, `COALESCE` is more versatile as it can take multiple arguments and return the first non-null value.

#### Example
```sql
IFNULL(pref.prefecture_name, "")
```

#### Solution
Replace `IFNULL` with `COALESCE` for better compatibility and flexibility.

#### Mocked Example
```sql
COALESCE(pref.prefecture_name, "")
```

## Conclusion

The transition from MySQL 5.7 to 8.0 requires careful attention to SQL query syntax and behavior. The issues outlined in this report can lead to failures or unexpected behavior if not addressed. By implementing the suggested changes, the SQL queries in the provided TypeScript code should function correctly in MySQL 8.0. 

Please ensure to thoroughly test the updated queries to confirm their expected behavior in the new database environment.