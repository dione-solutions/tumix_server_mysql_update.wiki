# Report on SQL Query Failures after MySQL Upgrade from 5.7 to 8.0

## Overview
After upgrading the MySQL database from version 5.7 to version 8.0, several SQL queries in the TypeScript code have begun to fail. The primary issues arise from changes in SQL syntax and behavior in MySQL 8.0. Below is a detailed analysis of the failing queries, their updated versions, and examples of how to implement the changes.

---

## Failing Queries and Solutions

### 1. Update Queries with `EXISTS` Clause

#### Problem
The following queries use the `EXISTS` clause with a subquery to check for the existence of records. MySQL 8.0 has stricter rules regarding the use of `EXISTS` with correlated subqueries, which may lead to unexpected behaviors.

```sql
update cargo_load_place_pattern
set deletedAt = now(),
    updated_user_no = $user_no
where cargo_pattern_no = $cargo_pattern_no
  and deletedAt is null
  and exists
  ( select updatedAt from
    (
      select updatedAt from cargo_load_place_pattern
      where cargo_pattern_no = $cargo_pattern_no
        and deletedAt is null
        and updatedAt = $updatedAt
    ) as temp
  )
```

#### Solution
To resolve this, rewrite the query to use a `JOIN` instead of `EXISTS`. This approach improves readability and adheres to the new standards.

```sql
UPDATE cargo_load_place_pattern clp
JOIN (
    SELECT updatedAt FROM cargo_load_place_pattern
    WHERE cargo_pattern_no = $cargo_pattern_no
      AND deletedAt IS NULL
      AND updatedAt = $updatedAt
) AS temp ON clp.updatedAt = temp.updatedAt
SET clp.deletedAt = NOW(),
    clp.updated_user_no = $user_no
WHERE clp.cargo_pattern_no = $cargo_pattern_no
  AND clp.deletedAt IS NULL;
```

#### Mocked Example
Assuming `cargo_pattern_no = 1` and `updatedAt = '2023-10-01 12:00:00'`, the query will now effectively find and update the records.

---

### 2. Use of `DELETE` with `EXISTS`

#### Problem
Similar to the previous issue, the following queries use `EXISTS` to delete records. This is also impacted by the stricter rules in MySQL 8.0.

```sql
UPDATE cargo_truck_pattern
SET deletedAt = now(),
    updated_user_no = $user_no
WHERE cargo_pattern_no = $cargo_pattern_no
  AND deletedAt IS NULL
  AND EXISTS
  ( SELECT updatedAt FROM
    (
      SELECT updatedAt FROM cargo_truck_pattern
      WHERE cargo_pattern_no = $cargo_pattern_no
        AND deletedAt IS NULL
        AND updatedAt = $updatedAt
    ) AS temp
  )
```

#### Solution
Similar to the first case, change this to a `JOIN` to ensure compatibility with MySQL 8.0.

```sql
UPDATE cargo_truck_pattern ct
JOIN (
    SELECT updatedAt FROM cargo_truck_pattern
    WHERE cargo_pattern_no = $cargo_pattern_no
      AND deletedAt IS NULL
      AND updatedAt = $updatedAt
) AS temp ON ct.updatedAt = temp.updatedAt
SET ct.deletedAt = NOW(),
    ct.updated_user_no = $user_no
WHERE ct.cargo_pattern_no = $cargo_pattern_no
  AND ct.deletedAt IS NULL;
```

#### Mocked Example
This updated query will delete records for `cargo_pattern_no = 1` and `updatedAt = '2023-10-01 12:00:00'`.

---

### 3. General Syntax Updates in SQL

#### Problem
The use of placeholder variables in SQL statements has changed slightly in MySQL 8.0. Ensure that you are using the correct syntax for variable binding.

#### Solution
Replace `$variable_name` with `:variable_name` for parameter binding in SQL queries.

**Before:**
```sql
WHERE cargo_pattern_no = $cargo_pattern_no
```

**After:**
```sql
WHERE cargo_pattern_no = :cargo_pattern_no
```

#### Mocked Example
This change should be applied uniformly across all queries that bind variables.

---

## Conclusion
The upgrade from MySQL 5.7 to 8.0 necessitates several changes to ensure compatibility with the new SQL standards. The major issues revolve around the use of `EXISTS` with correlated subqueries, which can be resolved by converting these queries to use `JOIN` statements. Additionally, ensure that all variable bindings are updated from `$variable_name` to `:variable_name`. 

Applying these updates should restore functionality to the affected SQL queries and improve the overall robustness of the application.