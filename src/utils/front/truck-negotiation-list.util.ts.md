# SQL Update Report for TypeScript Code Migration from MySQL 5.7 to 8.0

## Overview
The following report identifies SQL queries within the TypeScript code that are likely to fail after migrating from MySQL 5.7 to 8.0. The changes in MySQL 8.0 may introduce stricter SQL syntax and behavior, particularly around default values, NULL handling, and reserved keywords.

## Identified Issues and Suggested Fixes

### 1. Use of `NULL` in Queries
#### Issue
The queries often use `NULL` explicitly in `SELECT` statements, which MySQL 8.0 may interpret differently, especially when used in conditions.

#### Example
```sql
select
    null truck_negotiation_no, -- 売り中なのでnull
```

#### Suggested Fix
Replace instances of `NULL` with `CAST(NULL AS type)` where type is the expected data type. For instance:
```sql
select
    CAST(NULL AS INT) as truck_negotiation_no, -- 売り中なのでnull
```

### 2. `IFNULL` Function Usage
#### Issue
The `IFNULL` function is still valid, but its behavior may cause issues if the types being compared are inconsistent.

#### Example
```sql
then ifnull(q.priority_fare_amount, 0) + ifnull(q.priority_charge_amount, 0)
```

#### Suggested Fix
Ensure that both arguments of `IFNULL` are of the same data type or use `COALESCE` instead:
```sql
then COALESCE(q.priority_fare_amount, 0) + COALESCE(q.priority_charge_amount, 0)
```

### 3. Reserved Keywords
#### Issue
Identifiers that are reserved keywords in MySQL 8.0 may cause issues if they are used as column names without backticks.

#### Example
```sql
count(*) as search_result_nums
```

#### Suggested Fix
Always use backticks for identifiers that might conflict with reserved keywords:
```sql
count(*) as `search_result_nums`
```

### 4. Handling of Deleted Rows
#### Issue
The logic for checking deleted rows (using `deletedAt`) may not conform to new practices in MySQL 8.0.

#### Example
```sql
and (n.deletedAt > now() or n.deletedAt is null)
```

#### Suggested Fix
Use `IS NULL` checks more explicitly:
```sql
and (n.deletedAt IS NULL OR n.deletedAt > NOW())
```

### 5. Use of `DATE_ADD` and `INTERVAL`
#### Issue
The `DATE_ADD` function is valid but may require careful handling of time intervals.

#### Example
```sql
and DATE_ADD(d.from_date, INTERVAL ${ limit_day } DAY) > current_date()
```

#### Suggested Fix
Ensure that `INTERVAL` is used correctly:
```sql
and d.from_date + INTERVAL ${ limit_day } DAY > CURRENT_DATE()
```

### 6. Subquery Handling
#### Issue
The handling of subqueries might need optimization, as MySQL 8.0 has improved its optimizer.

#### Example
```sql
(select count(rgu.request_group_user_no)
 from supplier s
 left join request_group_user rgu on rgu.supplier_no = s.supplier_no
 where s.office_no = :office_no)
```

#### Suggested Fix
Consider rewriting subqueries as `JOIN` statements where applicable for better performance:
```sql
SELECT COUNT(rgu.request_group_user_no)
FROM supplier s
LEFT JOIN request_group_user rgu ON rgu.supplier_no = s.supplier_no
WHERE s.office_no = :office_no
```

## Conclusion
The migration from MySQL 5.7 to 8.0 necessitates careful adjustments in SQL queries to ensure compatibility. The issues highlighted in this report, along with suggested fixes, should help mitigate any potential problems during this transition. It is advisable to thoroughly test the updated queries in a development environment before deploying them to production.