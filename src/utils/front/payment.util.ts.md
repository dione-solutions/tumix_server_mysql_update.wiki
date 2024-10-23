# Upgrade Report: SQL Queries Compatibility with MySQL 8.0

## Overview
Following the upgrade from MySQL 5.7 to MySQL 8.0, several SQL queries within the TypeScript codebase have encountered compatibility issues. Below, we outline the specific problems with each query, along with mocked examples and suggested solutions to ensure compatibility with the new database version.

## Identified Issues and Solutions

### 1. **Use of the `IFNULL` Function**

#### Problem
The `IFNULL` function may behave differently due to stricter SQL modes in MySQL 8.0. If it receives an unexpected data type, it could cause a runtime error.

#### Example
```sql
IFNULL(s_corporation_name_kana, o_corporation_name_kana) AS sort_corporation_name_kana
```

#### Suggested Update
Instead of using `IFNULL`, use `COALESCE`, which is more versatile and compliant with the SQL standard.

#### Updated Query
```sql
COALESCE(s_corporation_name_kana, o_corporation_name_kana) AS sort_corporation_name_kana
```

---

### 2. **Subquery Returns Multiple Rows**

#### Problem
In MySQL 8.0, a subquery must return a single row when used in a context that expects a single value. If any subquery returns multiple rows, it will throw an error.

#### Example
```sql
(select GROUP_CONCAT(oso.service_option_no) from office_service_option oso where oso.office_no = o.office_no and oso.deletedAt is null) AS o_service_option_nos
```

#### Suggested Update
Ensure that the subquery returns a single value, or handle the case where it may return multiple values.

#### Updated Query
```sql
(select GROUP_CONCAT(oso.service_option_no) from office_service_option oso where oso.office_no = o.office_no and oso.deletedAt is null LIMIT 1) AS o_service_option_nos
```

---

### 3. **Use of `GROUP_CONCAT` with SEPARATOR**

#### Problem
The `GROUP_CONCAT` function may fail if the `SEPARATOR` is not specified correctly or if the column has NULL values.

#### Example
```sql
GROUP_CONCAT(fare_amount_breakdown SEPARATOR ',') AS fare_amount_breakdown
```

#### Suggested Update
Wrap the column in `COALESCE` to handle NULL values, ensuring that `GROUP_CONCAT` does not return unexpected results.

#### Updated Query
```sql
GROUP_CONCAT(COALESCE(fare_amount_breakdown, '') SEPARATOR ',') AS fare_amount_breakdown
```

---

### 4. **Use of `EXTRACT` Function**

#### Problem
The `EXTRACT` function can return NULL if the underlying data is not valid, which may lead to unexpected behavior.

#### Example
```sql
EXTRACT(YEAR FROM MAX(IFNULL(clp_ps.load_date,sr1.end_datetime))) AS max_unload_date_year
```

#### Suggested Update
Add a condition to handle the possibility of NULL values being extracted.

#### Updated Query
```sql
EXTRACT(YEAR FROM COALESCE(MAX(clp_ps.load_date), MAX(sr1.end_datetime))) AS max_unload_date_year
```

---

### 5. **Improper Use of `LIKE` with Wildcards**

#### Problem
Wildcard usage with `LIKE` may lead to performance issues or errors if not handled properly.

#### Example
```sql
(s.corporation_name LIKE $corporationName OR o.corporation_name LIKE $corporationName)
```

#### Suggested Update
Ensure that the variables being used with `LIKE` are properly formatted and escaped to avoid SQL injection risks.

#### Updated Query
```sql
(s.corporation_name LIKE CONCAT('%', :corporationName, '%') OR o.corporation_name LIKE CONCAT('%', :corporationName, '%'))
```

---

## Conclusion
These updates are crucial for ensuring compatibility with MySQL 8.0. Each suggested change addresses potential runtime errors or performance issues that could arise from the stricter SQL standards introduced in this version. It is recommended to thoroughly test each query after making these changes to confirm their functionality in the upgraded environment.