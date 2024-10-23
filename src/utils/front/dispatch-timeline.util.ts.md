# Report on SQL Queries Failing Due to MySQL Upgrade from 5.7 to 8.0

The code provided contains several SQL queries that may have compatibility issues after upgrading from MySQL version 5.7 to version 8.0. Below is a detailed analysis of each problematic query, including suggested modifications.

## 1. Variable Binding Syntax

### Problem
The code uses the variable binding syntax `$variable_name`, which is not supported in MySQL 8.0. Instead, named parameters should be used with `:variable_name`.

### Example
```sql
-- Original Query
WHERE c.chip_no = $chip_no

-- Updated Query
WHERE c.chip_no = :chip_no
```

### Suggested Update
Change all occurrences of `$variable_name` to `:variable_name` in the SQL queries.

---

## 2. Handling `now()` in Conditions

### Problem
The expression `deletedAt > now()` may yield unexpected results due to changes in the way MySQL handles time zones and default values. 

### Example
```sql
-- Original Query
WHERE ( c.deletedAt > now() OR c.deletedAt IS NULL )

-- Updated Query
WHERE ( c.deletedAt IS NULL OR c.deletedAt > CURRENT_TIMESTAMP )
```

### Suggested Update
Change all instances of `now()` to `CURRENT_TIMESTAMP`.

---

## 3. `LEFT OUTER JOIN` with `NULL` Checks

### Problem
In MySQL 8.0, `NULL` checks in conditions that involve `LEFT OUTER JOIN` may behave differently. 

### Example
```sql
-- Original Query
LEFT JOIN contract_request AS cr ON cr.shipping_request_no = sc.shipping_request_no AND ( cr.deletedAt > now() OR cr.deletedAt IS NULL )

-- Updated Query
LEFT JOIN contract_request AS cr ON cr.shipping_request_no = sc.shipping_request_no AND ( cr.deletedAt IS NULL OR cr.deletedAt > CURRENT_TIMESTAMP )
```

### Suggested Update
Ensure that all `LEFT JOIN` conditions correctly check for `NULL` values as shown above.

---

## 4. `IFNULL` Function Usage

### Problem
The `IFNULL` function is still supported, but it's good practice to use `COALESCE` for better compatibility with other SQL standards.

### Example
```sql
-- Original Query
SELECT IFNULL(column_name, 'default_value') AS alias_name

-- Updated Query
SELECT COALESCE(column_name, 'default_value') AS alias_name
```

### Suggested Update
Replace `IFNULL` with `COALESCE` where applicable.

---

## 5. Use of `UNION` with `ORDER BY`

### Problem
MySQL 8.0 requires that each individual `SELECT` statement within a `UNION` must have the same number of columns.

### Example
```sql
-- Original Query with UNION
SELECT column1, column2 FROM table1
UNION
SELECT column1, column2, column3 FROM table2 -- Error: different number of columns

-- Updated Query
SELECT column1, column2, NULL AS column3 FROM table1
UNION
SELECT column1, column2, column3 FROM table2
```

### Suggested Update
Ensure that each part of the `UNION` has the same number of columns.

---

## 6. `GROUP BY` and `ORDER BY` Clause Changes

### Problem
In MySQL 8.0, `GROUP BY` and `ORDER BY` clauses are more strictly enforced. All columns in the `SELECT` statement must be either aggregated or included in the `GROUP BY` clause.

### Example
```sql
-- Original Query
SELECT column1, column2 FROM table GROUP BY column1

-- Updated Query
SELECT column1, MAX(column2) FROM table GROUP BY column1
```

### Suggested Update
Review all queries with `GROUP BY` and ensure all selected columns are either aggregated or grouped.

---

## Conclusion

The upgrade from MySQL 5.7 to 8.0 necessitates several changes to the SQL queries used in the provided TypeScript code. The changes primarily involve updating variable binding syntax, ensuring proper handling of `NULL` values, and compliance with stricter `UNION` and `GROUP BY` rules. 

To ensure complete compatibility, it is essential to rigorously test each updated query against the MySQL 8.0 database after implementing the suggested modifications.