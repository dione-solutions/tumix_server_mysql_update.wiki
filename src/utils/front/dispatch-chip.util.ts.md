# SQL Migration Report for DispatchChipUtil

This report outlines the SQL queries in the `dispatch-chip.util.ts` file that may fail after updating the SQL database from version 5.7 to 8.0. Each section describes the potential issue, provides a mocked example, and explains how to update the query for compatibility with the new database version.

## 1. Use of `NOW()` Function

### Problem:
In MySQL 8.0, the behavior of `NOW()` has changed. It is important to ensure that the use of `NOW()` correctly reflects the current timestamp when used in conditions.

### Current Query Example:
```sql
AND (tn11.deletedAt > now() OR tn11.deletedAt IS NULL)
```

### Suggested Update:
Replace `NOW()` with `CURRENT_TIMESTAMP` for clarity and compatibility.

### Updated Query:
```sql
AND (tn11.deletedAt > CURRENT_TIMESTAMP OR tn11.deletedAt IS NULL)
```

---

## 2. Use of `IFNULL()`

### Problem:
While `IFNULL()` is still supported in MySQL 8.0, consider using `COALESCE()` for better standards compliance and readability.

### Current Query Example:
```sql
IFNULL( IFNULL( o15.corporation_name, s14.corporation_name ), o13.corporation_name ) AS corporation_name_1
```

### Suggested Update:
Replace `IFNULL()` with `COALESCE()`.

### Updated Query:
```sql
COALESCE( o15.corporation_name, s14.corporation_name, o13.corporation_name ) AS corporation_name_1
```

---

## 3. Use of `FORCE INDEX`

### Problem:
The `FORCE INDEX` hint may not be required or could be deprecated in the new version. Using it can lead to unexpected behavior if the optimizer chooses to ignore it.

### Current Query Example:
```sql
LEFT OUTER JOIN agreement AS a26
 FORCE INDEX(truck_negotiation_no)
ON a26.truck_negotiation_no = tn6.truck_negotiation_no
```

### Suggested Update:
Remove the `FORCE INDEX` if it is not essential for performance.

### Updated Query:
```sql
LEFT OUTER JOIN agreement AS a26
ON a26.truck_negotiation_no = tn6.truck_negotiation_no
```

---

## 4. Changes in JSON Functions

### Problem:
MySQL 8.0 introduced new JSON functions. Ensure that any JSON-related queries are updated to utilize these functions properly.

### Current Query Example:
```sql
SELECT JSON_EXTRACT(data, '$.key') AS value FROM table WHERE ...
```

### Suggested Update:
If using JSON functions, ensure they are compatible with the new syntax and functions.

### Updated Query:
```sql
SELECT JSON_UNQUOTE(JSON_EXTRACT(data, '$.key')) AS value FROM table WHERE ...
```

---

## 5. Use of Deprecated Features

### Problem:
Certain features and behaviors that were previously allowed may be deprecated in MySQL 8.0. For example, implicit conversions and certain data types may need to be explicitly defined.

### Current Query Example:
```sql
SELECT * FROM table WHERE column = 'value'
```

### Suggested Update:
Ensure that all string comparisons are done with the correct character set and collation.

### Updated Query:
```sql
SELECT * FROM table WHERE column COLLATE utf8mb4_unicode_ci = 'value'
```

---

## 6. Changes in Full-Text Search

### Problem:
If your application uses full-text search, MySQL 8.0 has changed how it handles full-text indexes. Ensure compatibility with the new full-text search features.

### Current Query Example:
```sql
SELECT * FROM articles WHERE MATCH(title, body) AGAINST('search term')
```

### Suggested Update:
Make sure your full-text search is indexed properly and consider using the new `IN NATURAL LANGUAGE MODE` syntax if appropriate.

### Updated Query:
```sql
SELECT * FROM articles WHERE MATCH(title, body) AGAINST('search term' IN NATURAL LANGUAGE MODE)
```

---

## Conclusion

The migration from MySQL 5.7 to 8.0 may introduce compatibility issues due to changes in function behavior, deprecated features, and improvements in performance. Each query should be reviewed and tested to ensure functionality in the new version. The above examples provide a starting point for the necessary changes to the SQL queries within the `dispatch-chip.util.ts` file. 

It is highly recommended to run a test suite against the updated queries to identify any additional issues that may arise from the migration.