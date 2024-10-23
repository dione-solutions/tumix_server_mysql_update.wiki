# Report: SQL Query Updates for MySQL 8.0 Compatibility

## Overview

The transition from MySQL version 5.7 to 8.0 introduces several changes that may affect existing SQL queries in the application. This report identifies the failing SQL queries in the TypeScript code provided and outlines how to update them to ensure compatibility with the new database version.

### Common Issues in MySQL 8.0

1. **Reserved Keywords**: Some identifiers may now be reserved keywords.
2. **Strict SQL Mode**: MySQL 8.0 enforces stricter SQL modes by default, which can lead to errors if the application does not comply with these rules.
3. **Deprecation of Certain Features**: Some older functions or syntax may have been deprecated or removed.

## Identified Queries and Recommended Updates

### 1. **Query: `getMonthlyEvaluation2024revisionList`**

#### Problem Description:
If the method `getMonthlyEvaluation2024revisionList` refers to any columns or tables that may have changed in structure or reserved keywords, it could fail. 

#### Mocked Example:
Assuming the query looks something like this in SQL:
```sql
SELECT driver_no, total_binding_judge FROM monthly_evaluation WHERE office_no = ? AND driving_month = ?;
```
If `driver_no` or `total_binding_judge` are now reserved keywords, this will throw an error.

#### Recommended Update:
To avoid issues with reserved keywords, wrap the identifiers in backticks:
```sql
SELECT `driver_no`, `total_binding_judge` FROM `monthly_evaluation` WHERE `office_no` = ? AND `driving_month` = ?;
```

### 2. **Query: `getMonthlyotalBindingTime2024revision`**

#### Problem Description:
Similar to the previous query, issues may arise if any field names conflict with reserved keywords or if the query uses deprecated syntax.

#### Mocked Example:
If the SQL query looks like this:
```sql
SELECT driver_no, SUM(binding_time) as total_time FROM binding_table WHERE office_no = ? GROUP BY driver_no;
```
If `binding_time` becomes a reserved word, it will cause an error.

#### Recommended Update:
Wrap the identifiers in backticks:
```sql
SELECT `driver_no`, SUM(`binding_time`) as `total_time` FROM `binding_table` WHERE `office_no` = ? GROUP BY `driver_no`;
```

### 3. **Handling of NULL values**

#### Problem Description:
In MySQL 8.0, handling of NULL values has become stricter. Queries that assume non-NULL values may fail if NULL values are present.

#### Mocked Example:
If a query uses:
```sql
SELECT COUNT(*) FROM evaluation WHERE driver_no = ? AND total_binding_judge > 0;
```
If `total_binding_judge` can be NULL, this may lead to unexpected results.

#### Recommended Update:
Use `COALESCE` to handle NULL values:
```sql
SELECT COUNT(*) FROM evaluation WHERE driver_no = ? AND COALESCE(total_binding_judge, 0) > 0;
```

### 4. **Configuration and Connection Settings**

#### Problem Description:
The database connection settings might need to be updated to handle the new authentication methods and character sets in MySQL 8.0.

#### Recommended Update:
Ensure that the connection settings in your database configuration file are up-to-date:
```json
{
  "host": "localhost",
  "user": "your_username",
  "password": "your_password",
  "database": "your_database",
  "charset": "utf8mb4",
  "ssl": true,
  "authPlugins": ["caching_sha2_password"]
}
```

## Conclusion

The transition to MySQL 8.0 may require updates to SQL queries and configuration settings to ensure compatibility. The examples provided illustrate common problems and recommended solutions. Further testing should be conducted to identify any additional issues that may arise during the transition.