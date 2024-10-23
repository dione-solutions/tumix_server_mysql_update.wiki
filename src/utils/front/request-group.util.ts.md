# SQL Query Update Report for MySQL 8.0 Compatibility

## Overview
With the upgrade from MySQL 5.7 to 8.0, certain SQL syntax and behaviors have changed. This report identifies segments of the provided TypeScript code that may fail due to these changes and provides suggestions for updating the queries.

## Identified Issues and Fixes

### 1. Use of `GROUP_CONCAT` Without Explicit Length
**Problem:**
In MySQL 8.0, the default maximum length for `GROUP_CONCAT` results is 1024 characters. If the concatenated results exceed this length, they will be truncated, potentially leading to data loss.

**Example Query:**
```sql
(select GROUP_CONCAT(oso.service_option_no) from office_service_option oso where oso.office_no = o.office_no and oso.deletedAt is null)
```

**Suggested Fix:**
Explicitly define the maximum length for `GROUP_CONCAT`. Use `SET SESSION group_concat_max_len = <desired_length>;` before running the query or specify a length in the `GROUP_CONCAT` function.

**Updated Query:**
```sql
(select GROUP_CONCAT(oso.service_option_no SEPARATOR ',') from office_service_option oso where oso.office_no = o.office_no and oso.deletedAt is null)
```

### 2. Use of `now()` Function
**Problem:**
The `now()` function returns the current date and time in MySQL. If the database is set to a strict mode, comparisons involving `now()` may fail if the date is not in the expected format.

**Example Query:**
```sql
and (r.deletedAt > now() or r.deletedAt is null)
```

**Suggested Fix:**
Use `CURRENT_TIMESTAMP` instead of `now()`, as it is more consistent and preferred in MySQL 8.0.

**Updated Query:**
```sql
and (r.deletedAt > CURRENT_TIMESTAMP or r.deletedAt is null)
```

### 3. Use of `FIND_IN_SET`
**Problem:**
The `FIND_IN_SET` function may not behave as expected if the underlying data contains null values or is improperly indexed.

**Example Query:**
```sql
and FIND_IN_SET( $item_category_no, pride_item_category_no)
```

**Suggested Fix:**
Ensure that the column `pride_item_category_no` contains valid comma-separated values and consider indexing it or using a proper join instead of `FIND_IN_SET`.

**Updated Query:**
Consider refactoring this logic to use a proper join instead of `FIND_IN_SET`:
```sql
JOIN pride_item_category p ON FIND_IN_SET(p.item_category_no, pride_item_category_no)
```

### 4. Bind Parameter Syntax
**Problem:**
The older `$parameter` syntax for bind parameters may not be compatible with the latest Sequelize and MySQL connector versions.

**Example Query:**
```sql
where r.request_group_no = $request_group_no
```

**Suggested Fix:**
Use the `:parameter` syntax for bind parameters instead.

**Updated Query:**
```sql
where r.request_group_no = :request_group_no
```

### 5. Handling of `deletedAt` Fields
**Problem:**
The handling of soft-deleted records may require more explicit checks in MySQL 8.0. 

**Example Query:**
```sql
and (r.deletedAt > now() or r.deletedAt is null)
```

**Suggested Fix:**
Consider using `IS NULL` checks consistently, as this may yield clearer results.

**Updated Query:**
```sql
and (r.deletedAt IS NULL OR r.deletedAt > CURRENT_TIMESTAMP)
```

## Conclusion
The provided TypeScript code contains several SQL queries that may fail under MySQL 8.0 due to changes in behavior and syntax. By updating the queries as outlined in this report, compatibility with the new database version can be ensured. Testing should be conducted after implementing these changes to confirm that all queries return the expected results.