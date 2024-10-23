# SQL Query Update Report for MySQL 8.0 Compatibility

## Overview
The TypeScript code provided interacts with a MySQL database using Sequelize ORM. Following the upgrade from MySQL 5.7 to 8.0, certain SQL queries may no longer function as expected. This report identifies potential issues and provides recommendations for updates to ensure compatibility with the new database version.

## Identified Issues and Solutions

### 1. **Use of `FIND_IN_SET` with Invalid Data**
#### Problem
The `FIND_IN_SET` function may behave differently in MySQL 8.0 when the input data contains invalid or unexpected formats. If the lists passed in `from_pref_no_list` or `to_pref_no_list` are empty or contain invalid values, it can lead to unexpected results.

#### Example
```sql
AND (
    FIND_IN_SET(clpFr.prefecture_no, '${condFromAreaSearch}')
)
```

#### Solution
Validate the input data to ensure that only valid integers are passed to `FIND_IN_SET`. Consider using a different approach for filtering, such as a `JOIN` or `IN` clause.

### 2. **Use of `STR_TO_DATE` with Variables**
#### Problem
MySQL 8.0 is stricter with date formatting. If the variables `load_date_from`, `load_date_to`, etc., are not properly formatted, the conversion may fail.

#### Example
```sql
AND ( STR_TO_DATE($load_date_from, '%Y-%m-%d') <= clpFr.load_date )
```

#### Solution
Ensure that the date variables are formatted correctly before passing them into the SQL query. Use the `moment` library to format dates consistently.

### 3. **Deprecation of `IFNULL`**
#### Problem
While `IFNULL` is still supported, its usage can be replaced with the `COALESCE` function, which is more standard and may be optimized in MySQL 8.0.

#### Example
```sql
THEN (IFNULL(n.priority_fare_amount,0) + IFNULL(n.priority_charge_amount,0))
```

#### Solution
Update the query to use `COALESCE` instead:
```sql
THEN (COALESCE(n.priority_fare_amount,0) + COALESCE(n.priority_charge_amount,0))
```

### 4. **Use of `NOW()` in Conditions**
#### Problem
Using `NOW()` in conditions may lead to unexpected behavior due to changes in how MySQL handles time zones and date functions in version 8.0.

#### Example
```sql
AND (clpFrCnt.deletedAt > NOW() OR clpFrCnt.deletedAt IS NULL)
```

#### Solution
Consider using `CURRENT_TIMESTAMP` or explicitly specifying the timezone in the query. Review the logic to ensure that it aligns with the application’s timezone requirements.

### 5. **Handling of `STRAIGHT_JOIN`**
#### Problem
`STRAIGHT_JOIN` is still supported, but its necessity should be re-evaluated, as query optimization in MySQL 8.0 may handle join orders differently.

#### Example
```sql
STRAIGHT_JOIN office o ON o.office_no = q.created_office_no
```

#### Solution
Remove `STRAIGHT_JOIN` unless absolutely necessary. Validate the performance of the query without it.

### 6. **Query Performance and Optimization**
#### Problem
MySQL 8.0 has made significant improvements in query optimization. Queries that previously relied on certain indexes or `FORCE INDEX` may not perform as expected.

#### Solution
- Review the execution plan of the queries using `EXPLAIN` to identify potential improvements.
- Consider removing `FORCE INDEX` if the optimizer can correctly choose the best index.
- Ensure statistics are updated on the database for better optimization.

## Conclusion
The transition from MySQL 5.7 to 8.0 can introduce compatibility issues due to stricter syntax, behavior changes, and performance optimizations. It is imperative to review and test each SQL query for compatibility, ensuring that all date formats, conditions, and functions align with the new standards. Regularly testing the application against the new database version in a staging environment is recommended to identify and resolve any issues before deployment.