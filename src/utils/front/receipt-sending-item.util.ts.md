# SQL Query Update Report for Migration from MySQL 5.7 to 8.0

## Overview
After migrating the database from MySQL 5.7 to 8.0, several SQL queries have failed due to changes in SQL syntax, reserved keywords, and other compatibility issues. Below is a detailed report of the identified issues within the provided TypeScript code, along with examples and recommended fixes.

## Identified Issues and Fixes

### 1. Use of `IS NULL` with `deletedAt`
**Problem:** 
In MySQL 8.0, the handling of `IS NULL` conditions has become stricter. Queries that check for `deletedAt IS NULL` might fail if the column is not defined properly or if there are implicit type conversions.

**Example:**
```sql
AND t.deletedAt IS NULL
```

**Fix:**
Ensure that `deletedAt` is indexed and properly defined in the schema. If needed, explicitly cast `deletedAt` to NULL-comparable types.

### 2. Use of `GROUP BY` with Non-Aggregated Columns
**Problem:**
MySQL 8.0 strictly enforces the SQL standard for `GROUP BY` clauses, which means that all selected columns must either be aggregated or included in the `GROUP BY` clause.

**Example:**
```sql
SELECT shipping_contract_no, cargo_no, max(receipt_sending_item_output_no) 
FROM receipt_sending_item_output
GROUP BY shipping_contract_no, cargo_no
```

**Fix:**
If the query uses non-aggregated columns, either add those to the `GROUP BY` clause or ensure that they are aggregated.

### 3. Use of `$` Placeholder for Bind Variables
**Problem:**
The `$` placeholder for bind variables is not supported in MySQL 8.0 when using Sequelize. Instead, the named parameters should be prefixed with `:`.

**Example:**
```sql
WHERE clp.load_date = $timelineDate
```

**Fix:**
Change all instances of `$variableName` to `:variableName`.

**Updated Query:**
```sql
WHERE clp.load_date = :timelineDate
```

### 4. Use of `DISTINCT` with `UNION ALL`
**Problem:**
Using `DISTINCT` in combination with `UNION ALL` can lead to confusion and inefficiencies, especially as MySQL 8.0 optimizes query plans differently than 5.7.

**Example:**
```sql
SELECT DISTINCT ...
UNION ALL
SELECT DISTINCT ...
```

**Fix:**
Remove `DISTINCT` if the `UNION ALL` is used, or switch to `UNION` if duplicates need to be eliminated.

### 5. Deprecated Functions and Syntax
**Problem:**
Some functions and syntax used in the SQL queries may be deprecated or altered in MySQL 8.0.

**Example:**
```sql
ORDER BY corporation_name, office_name
```

**Fix:**
Double-check that all functions and orderings used are still supported and behave as expected. For instance, ensure that `corporation_name` and `office_name` are still valid columns.

### 6. String Interpolation in SQL Statements
**Problem:**
Directly embedding variables into SQL statements can lead to SQL injection vulnerabilities and errors due to improper formatting.

**Example:**
```sql
AND c.chip_type IN(${CHIP_TYPE.OWN_CARGO_CHIP}, ${CHIP_TYPE.CUT_SHIPPING_LOAD_CHIP})
```

**Fix:**
Use parameterized queries instead of string interpolation. 

**Updated Query:**
```sql
AND c.chip_type IN(:ownCargoChip, :cutShippingLoadChip)
```

### 7. Changes in Reserved Keywords
**Problem:**
With the upgrade to MySQL 8.0, some keywords may have become reserved, which could cause syntax errors.

**Example:**
```sql
SELECT ...
FROM shipping_contract sc
JOIN contract_request cr ON cr.c_shipping_contract_no = sc.shipping_contract_no
```

**Fix:**
If `contract` or any other keyword is reserved, use backticks to escape the table names.

**Updated Query:**
```sql
FROM `shipping_contract` sc
JOIN `contract_request` cr ON cr.c_shipping_contract_no = sc.shipping_contract_no
```

## Conclusion
After reviewing the SQL queries in the TypeScript code, several key updates are necessary to ensure compatibility with MySQL 8.0. The changes primarily involve updating bind variable syntax, ensuring compliance with stricter SQL standards, and addressing potential reserved keyword issues. Testing each query post-update will be crucial to confirm functionality.