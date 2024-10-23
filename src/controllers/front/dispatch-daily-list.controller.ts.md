# SQL Migration Report for Dispatch Daily List Controller

This report outlines the issues encountered in the TypeScript code after the migration from SQL database version 5.7 to version 8.0. Each identified problem is described with an example of the failing query and recommendations for updates required to ensure compatibility with the new database version.

## 1. SQL Mode Changes

### Problem
MySQL 8.0 has stricter SQL mode settings compared to 5.7. The default SQL mode includes `STRICT_TRANS_TABLES`, `NO_ZERO_IN_DATE`, `NO_ZERO_DATE`, and `ERROR_FOR_DIVISION_BY_ZERO`. Queries that previously worked might now throw errors due to these stricter checks.

### Example
If the `dispatchDailyInfo` query returns rows with null or invalid dates, it may now fail due to `STRICT_TRANS_TABLES`.

### Update Recommendation
Ensure that date fields are validated before querying and handle potential null values appropriately. Consider using `COALESCE` in queries to provide default values for null dates.

```sql
SELECT * FROM dispatch WHERE dispatch_date IS NOT NULL;
```

## 2. Removal of `GROUP BY` Implicit Behavior

### Problem
In MySQL 8.0, the behavior of `GROUP BY` has been updated. Previously, it allowed non-aggregated columns in the `SELECT` clause that were not included in the `GROUP BY` clause. This is no longer permitted, leading to potential failures.

### Example
If there are queries similar to:

```sql
SELECT driver_no, COUNT(*) FROM dispatch GROUP BY driver_no;
```

This will fail if other non-aggregated columns are included without being in the `GROUP BY`.

### Update Recommendation
Ensure all non-aggregated columns in the `SELECT` statement are included in the `GROUP BY` clause or use aggregate functions appropriately.

```sql
SELECT driver_no, COUNT(*) FROM dispatch GROUP BY driver_no, some_other_column;
```

## 3. Changes in Default Character Set and Collation

### Problem
MySQL 8.0 defaults to `utf8mb4` for character sets, which might affect any string comparisons or sorts if the previous database used a different character set.

### Example
Queries that compare string values might yield unexpected results if the character set was not defined explicitly.

### Update Recommendation
Specify the character set in queries when necessary, especially for string comparisons.

```sql
SELECT * FROM dispatch WHERE name COLLATE utf8mb4_general_ci = 'example';
```

## 4. JSON Data Handling

### Problem
MySQL 8.0 provides enhanced JSON functionality. Queries that manipulate JSON data might fail if they use outdated methods or unsupported functions.

### Example
If the code uses JSON functions that were deprecated or changed in 8.0, such as:

```sql
SELECT JSON_EXTRACT(data, '$.field') FROM dispatch;
```

### Update Recommendation
Check and update any JSON manipulation functions according to the latest MySQL documentation. Use the new JSON functions available in 8.0.

```sql
SELECT JSON_UNQUOTE(JSON_EXTRACT(data, '$.field')) FROM dispatch;
```

## 5. Deprecation of Certain Functions

### Problem
Some SQL functions or features might have been deprecated or removed in MySQL 8.0. Any reliance on these will lead to failures.

### Example
Using functions like `SHOW VARIABLES LIKE 'lower_case_table_names';` may not work as expected if the feature was altered.

### Update Recommendation
Review the code for deprecated functions and replace them with their modern equivalents or remove them if no longer necessary.

```sql
-- Previous
SHOW VARIABLES LIKE 'lower_case_table_names';

-- Updated
SELECT @@lower_case_table_names;
```

## Conclusion

After migrating from MySQL 5.7 to 8.0, it is crucial to review all SQL queries in the TypeScript code for compatibility with the new version. The above issues represent common failures that may arise due to changes in SQL modes, stricter rules for `GROUP BY`, character set defaults, JSON handling improvements, and deprecations. Each identified problem should be approached with the recommendations provided to ensure the application functions correctly in the new environment.