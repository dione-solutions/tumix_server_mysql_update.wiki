# Report on SQL Query Failures after Database Update from MySQL 5.7 to 8.0

## Overview

After the upgrade from MySQL 5.7 to 8.0, certain SQL queries in the TypeScript code within the `truck-management.controller.ts` file are failing. The changes in MySQL 8.0 include stricter SQL syntax rules, changes in default behavior, and deprecated features. Below, we detail the specific queries that are likely to fail and provide examples and solutions for each.

## 1. Failing SQL Queries

### A. Use of Backticks for Aliases

#### Problem
In MySQL 8.0, the use of single quotes for aliasing columns can lead to ambiguity and unexpected behavior. This is particularly evident in the `search` method where aliases are defined using single quotes.

#### Example
```sql
,tt.truck_type_short_name AS 'truckType.truck_type_short_name'
```

#### Solution
Replace single quotes with backticks for column aliases:

```sql
,tt.truck_type_short_name AS `truckType.truck_type_short_name`
```

This change should be applied to all instances where single quotes are used for aliases.

---

### B. Use of `CONCAT` with `LIKE`

#### Problem
The use of `CONCAT` in the `WHERE` clause combined with `LIKE` is correct, but MySQL 8.0 may enforce stricter rules about null handling or string manipulations.

#### Example
```sql
AND CONCAT(IFNULL(t.truck_number_1, ''), t.truck_number_2) LIKE $truck_number
```

#### Solution
Ensure that the use of `CONCAT` correctly handles nulls and concatenates strings without ambiguity. It might also be prudent to use a different method of constructing the query if nulls are a concern.

```sql
AND CONCAT(COALESCE(t.truck_number_1, ''), COALESCE(t.truck_number_2, '')) LIKE $truck_number
```

---

### C. Implicit Type Conversions

#### Problem
MySQL 8.0 has tightened its rules around implicit type conversions. This can cause queries that rely on implicit conversions to fail.

#### Example
```sql
AND rem.data_type = $data_type
```

#### Solution
Ensure that `$data_type` is explicitly cast to the correct type if necessary before being bound in the query.

```ts
bind: {
    office_no: session.office_no,
    data_type: Number(condition.data_type), // Ensure it's a number
    tumix_key_no: condition.tumix_key_no
},
```

---

### D. Handling of `deletedAt` Columns

#### Problem
If the `deletedAt` columns are indexed differently or if the handling of nulls changes, queries utilizing these columns may fail.

#### Example
```sql
WHERE
    t.deletedAt IS NULL
```

#### Solution
Ensure that the logic correctly handles the `deletedAt` checks and that the database schema has not changed regarding these columns. If necessary, consider using `IS NOT NULL` for the opposite logic or checking the index status.

```sql
WHERE
    t.deletedAt IS NULL
    AND t.office_no = $office_no
```

---

## Conclusion

The transition from MySQL 5.7 to 8.0 necessitates careful review and potential refactoring of SQL queries in the codebase. The highlighted sections in the `truck-management.controller.ts` file may fail due to stricter syntax rules, handling of nulls, and implicit type conversions. Each query should be thoroughly tested after applying the proposed changes to ensure compatibility with MySQL 8.0.

### Next Steps
1. Implement the suggested changes in the queries.
2. Conduct unit tests to validate the functionality of the modified queries.
3. Monitor for any further issues that may arise from the database upgrade.