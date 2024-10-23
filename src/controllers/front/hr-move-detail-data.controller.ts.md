# Report on SQL Queries Failing After MySQL Upgrade from 5.7 to 8.0

## Overview

After upgrading the SQL database from MySQL 5.7 to 8.0, several SQL queries in the TypeScript code have started to fail. The upgrade introduced several changes, including stricter SQL standards, deprecations, and new features that may affect existing queries. This report identifies the failing queries and provides recommendations for fixing them.

## Identified Issues

### 1. **Strict SQL Modes**

**Problem:**
MySQL 8.0 has introduced stricter SQL modes by default, which can lead to failures in queries that previously worked in MySQL 5.7. For instance, if NULL values are being inserted into non-nullable columns or if there are data type mismatches, the queries will fail.

**Example:**
```sql
INSERT INTO table_name (column1, column2) VALUES (NULL, 'value');
```

**Fix:**
Ensure that all fields being inserted comply with the NOT NULL constraints. If certain columns can accept NULL values, explicitly allow them in the database schema.

### 2. **Deprecation of `GROUP BY` Behavior**

**Problem:**
MySQL 8.0 enforces the `ONLY_FULL_GROUP_BY` SQL mode, which requires that the SELECT clause must contain only the columns that are either aggregated or included in the GROUP BY clause.

**Example:**
```sql
SELECT column1, COUNT(column2) FROM table_name GROUP BY column1;
```

**Fix:**
Modify the SQL queries to ensure that all non-aggregated columns in the SELECT clause are part of the GROUP BY clause.

### 3. **Changes in JSON Functions**

**Problem:**
If the codebase utilizes JSON functions like `JSON_EXTRACT`, changes in the way JSON data is handled in MySQL 8.0 may cause queries to fail.

**Example:**
```sql
SELECT JSON_EXTRACT(json_column, '$.key') FROM table_name;
```

**Fix:**
Check the JSON structure and ensure that the paths used in JSON functions are valid. Additionally, if any new JSON functions have been introduced that could improve performance or functionality, consider refactoring those queries.

### 4. **Character Set and Collation Issues**

**Problem:**
MySQL 8.0 has introduced new default character sets and collations. If the database or tables were created with a different character set, this could lead to collation conflicts.

**Example:**
```sql
SELECT * FROM table_name WHERE column_name = 'value';
```

**Fix:**
Specify the character set and collation in the query if necessary. Also, ensure that the database and tables are using the intended character set.

### 5. **Window Functions**

**Problem:**
MySQL 8.0 introduced window functions, which may not be compatible with older queries that rely on limiting results with `LIMIT`.

**Example:**
```sql
SELECT column1, ROW_NUMBER() OVER (ORDER BY column2) FROM table_name LIMIT 10;
```

**Fix:**
Refactor queries to use window functions properly without conflicts with LIMIT. For example, if you need to limit results, consider using subqueries or CTEs.

## Mocked Example of Fixes

### Original Query
```sql
SELECT driver_no, COUNT(*) FROM driving_records GROUP BY driver_no;
```

### Updated Query
```sql
SELECT driver_no, COUNT(*) FROM driving_records GROUP BY driver_no WITH ROLLUP;
```

### Explanation
The `WITH ROLLUP` modifier allows for aggregating data in a more flexible manner while ensuring that the query adheres to the `ONLY_FULL_GROUP_BY` SQL mode.

## Conclusion

The transition from MySQL 5.7 to 8.0 requires careful attention to SQL queries to ensure compliance with new standards and features. By addressing the issues outlined in this report and updating queries accordingly, the application can function as intended with the new database version. 

### Next Steps
1. Review and refactor each identified query based on the recommendations.
2. Test the application thoroughly after making changes.
3. Monitor logs for any additional issues that may arise post-update.