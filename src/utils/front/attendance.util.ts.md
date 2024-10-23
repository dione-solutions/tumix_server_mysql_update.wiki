# Report on SQL Query Failures Due to MySQL Upgrade to Version 8.0

## Overview
The transition from MySQL 5.7 to 8.0 introduces several changes that can impact the execution of SQL queries. Below, I outline the specific queries in the provided TypeScript code that are likely to fail, along with descriptions of the issues and proposed solutions.

## Identified Issues and Solutions

### 1. Use of `$` for Bind Parameters
In MySQL 5.7, parameter binding using `$parameter_name` was permissible. However, in MySQL 8.0, the preferred syntax is `:parameter_name`. This change affects all queries in the provided code.

#### Example of Failures
```sql
AND wt.work_start_time >= $from_date
AND d.office_no = $office_no
AND wt.work_start_time < ( $to_date + INTERVAL 1 DAY )
```

#### Proposed Update
Change all instances of `$parameter_name` to `:parameter_name` in the queries.

#### Updated Code Snippet
```ts
AND wt.work_start_time >= :from_date
AND d.office_no = :office_no
AND wt.work_start_time < ( :to_date + INTERVAL 1 DAY )
```

### 2. Handling of `INTERVAL`
MySQL 8.0 continues to support the `INTERVAL` keyword, but there may be subtle changes in behavior with respect to date and time operations. Ensure that the use of `INTERVAL` aligns with the expected behavior.

#### Example of Failures
```sql
AND wt.work_start_time < ( $to_date + INTERVAL 1 DAY )
```

#### Proposed Update
Ensure that all uses of `INTERVAL` are valid and test the date arithmetic.

#### Updated Code Snippet
```ts
AND wt.work_start_time < ( :to_date + INTERVAL 1 DAY )
```

### 3. Use of `now()`
While `now()` is still supported, it is advisable to use `CURRENT_TIMESTAMP` for better clarity and to avoid any potential issues with time zone handling.

#### Example of Failures
```sql
( wt.deletedAt > now() OR wt.deletedAt IS NULL )
```

#### Proposed Update
Replace `now()` with `CURRENT_TIMESTAMP`.

#### Updated Code Snippet
```ts
( wt.deletedAt > CURRENT_TIMESTAMP OR wt.deletedAt IS NULL )
```

### 4. `JOIN` Order and Syntax
MySQL 8.0 has improved the optimizer, which may lead to changes in how joins are handled. Ensure that all join conditions are valid and check if the order of joins affects performance or results.

#### Example of Failures
```sql
INNER JOIN working_time AS wt ON d.driver_no = wt.driver_no
INNER JOIN driver_result AS dr ON wt.working_time_no = dr.working_time_no
```

#### Proposed Update
Verify that the join conditions are correct and properly indexed for performance.

#### Updated Code Snippet
No specific code change is required unless performance issues arise.

### 5. Handling of Null Values
MySQL 8.0 has introduced stricter handling of NULL values. Ensure that all queries that check for NULL values consider the new behavior.

#### Example of Failures
```sql
AND ( wt.deletedAt > now() OR wt.deletedAt IS NULL )
```

#### Proposed Update
Ensure that the logic accounts for any changes in how NULL values are handled.

#### Updated Code Snippet
```ts
AND ( wt.deletedAt > CURRENT_TIMESTAMP OR wt.deletedAt IS NULL )
```

## Conclusion
The primary changes needed to ensure compatibility with MySQL 8.0 involve updating parameter binding syntax, ensuring correct date and time handling, and verifying join conditions and NULL handling. By implementing the changes outlined above, the TypeScript code should function correctly with MySQL 8.0. Testing the updated queries in a staging environment is recommended to validate the fixes.