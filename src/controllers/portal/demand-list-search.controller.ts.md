# SQL Query Compatibility Report for Migration from MySQL 5.7 to 8.0

## Overview

The migration from MySQL 5.7 to 8.0 introduces several changes in SQL syntax and behavior, which may affect existing queries. This report identifies the segments of TypeScript code containing SQL queries that may fail and provides recommendations for updates to ensure compatibility with MySQL 8.0.

## Identified Issues and Recommendations

### 1. Use of `CURRENT_TIMESTAMP` Function

#### Problem
In the queries, `CURRENT_TIMESTAMP()` is being used in various conditions. In MySQL 8.0, the behavior of certain functions has changed, and it's encouraged to use `CURRENT_TIMESTAMP` without parentheses for consistency.

#### Example
**Current Syntax:**
```sql
AND ( 
    offices.stop_date >= CURRENT_TIMESTAMP ()
    OR offices.stop_date IS NULL 
)
```

**Recommended Update:**
```sql
AND ( 
    offices.stop_date >= CURRENT_TIMESTAMP
    OR offices.stop_date IS NULL 
)
```

### 2. Handling of `deletedAt` Columns

#### Problem
The checks for `deletedAt` columns using `>` and `IS NULL` may not behave as expected if the columns are not indexed. MySQL 8.0 may also enforce stricter behaviors regarding NULL handling.

#### Example
**Current Syntax:**
```sql
WHERE
(Demand.deletedAt > CURRENT_TIMESTAMP () OR Demand.deletedAt IS NULL)
```

**Recommended Update:**
```sql
WHERE
(Demand.deletedAt IS NULL OR Demand.deletedAt > CURRENT_TIMESTAMP)
```

### 3. Use of `FIND_IN_SET`

#### Problem
The `FIND_IN_SET` function may not perform optimally in MySQL 8.0, particularly with larger datasets. It's generally better to avoid this function when possible.

#### Example
**Current Syntax:**
```sql
AND (
    FIND_IN_SET(offices.prefecture_no, :area_search_r)
)
```

**Recommended Update:**
Consider using a more efficient JOIN operation or a subquery instead of `FIND_IN_SET`. For example:
```sql
AND offices.prefecture_no IN (SELECT TRIM(SUBSTRING_INDEX(SUBSTRING_INDEX(:area_search_r, ',', numbers.n), ',', -1)) AS value
                               FROM (SELECT 1 AS n UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5) numbers
                               WHERE CHAR_LENGTH(:area_search_r) - CHAR_LENGTH(REPLACE(:area_search_r, ',', '')) >= numbers.n - 1)
)
```

### 4. Use of `IFNULL` with Subqueries

#### Problem
Using `IFNULL` with subqueries may lead to unexpected results if the subquery returns no rows. The behavior of NULL handling has been updated in MySQL 8.0.

#### Example
**Current Syntax:**
```sql
, IFNULL(( SELECT ua.role FROM user_authority ua LEFT JOIN general_setting gs ON ua.role = gs.setting_value WHERE ua.user_no = offices_staff_user.user_no AND ua.deletedAt IS NULL AND gs.setting_type = 'AUTHORITY' AND gs.setting_key = 'ADMINISTRATOR' LIMIT 1 ), 0) AS "office.staff_user.administrator"
```

**Recommended Update:**
You might want to ensure that the subquery always returns a value, or refactor it to handle the absence of results gracefully.
```sql
, COALESCE((SELECT ua.role FROM user_authority ua LEFT JOIN general_setting gs ON ua.role = gs.setting_value WHERE ua.user_no = offices_staff_user.user_no AND ua.deletedAt IS NULL AND gs.setting_type = 'AUTHORITY' AND gs.setting_key = 'ADMINISTRATOR' LIMIT 1), 0) AS "office.staff_user.administrator"
```

### 5. Use of `LIMIT` with Named Parameters

#### Problem
In MySQL 8.0, using `LIMIT` with named parameters may not work as expected. It's better to use positional parameters.

#### Example
**Current Syntax:**
```sql
LIMIT :offset_r, :limit_r
```

**Recommended Update:**
Change to positional parameters:
```sql
LIMIT ?, ?
```
And adjust your replacements accordingly.

### Conclusion

These changes are essential for ensuring that the SQL queries in the TypeScript code work correctly with MySQL 8.0. Testing the updated queries in a development environment is recommended before deploying to production to confirm that the behavior is as expected.