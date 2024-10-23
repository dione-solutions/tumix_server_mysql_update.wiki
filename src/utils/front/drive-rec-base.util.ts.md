# SQL Query Update Report for MySQL 8.0 Migration

## Overview

After migrating from MySQL 5.7 to 8.0, several SQL queries in the TypeScript code have encountered issues due to changes in SQL syntax and behavior. This report outlines the queries that are likely to fail, the reasons for their failure, and the proposed solutions.

### 1. **Use of `DATE_FORMAT` in `WHERE` Clauses**

#### Problem:
MySQL 8.0 has stricter rules regarding the use of functions in the `WHERE` clause. Queries that rely on `DATE_FORMAT` may not behave as expected or could lead to performance issues.

#### Example:
```sql
WHERE DATE_FORMAT(driving_date, '%Y%m') = '${drivingMonth}'
```

#### Solution:
Instead of using `DATE_FORMAT`, use `BETWEEN` with the start and end of the month.

#### Updated Query:
```sql
WHERE driving_date BETWEEN '${moment(drivingMonth).startOf('month').format('YYYY-MM-DD')}' AND '${moment(drivingMonth).endOf('month').format('YYYY-MM-DD')}'
```

---

### 2. **Use of `IFNULL` in Aggregations**

#### Problem:
MySQL 8.0 has improved handling of NULL values, and the use of `IFNULL` might not be necessary in some contexts. Queries using `IFNULL` in aggregations may produce warnings or unexpected results.

#### Example:
```sql
SEC_TO_TIME(IFNULL(SUM(TIME_TO_SEC(drb.unscheduled_over_time)), 0)) AS unscheduled_over_time
```

#### Solution:
Use `COALESCE` or simply aggregate without `IFNULL`, as MySQL will handle NULLs appropriately.

#### Updated Query:
```sql
SEC_TO_TIME(SUM(TIME_TO_SEC(drb.unscheduled_over_time))) AS unscheduled_over_time
```

---

### 3. **Handling of JSON Functions**

#### Problem:
MySQL 8.0 has introduced enhancements in JSON handling, which may require updating the JSON functions used in the queries.

#### Example:
```sql
SUM(CASE WHEN JSON_EXTRACT(drb.general_additional_items, '$.general_purpose_number1') IS NOT NULL THEN JSON_EXTRACT(drb.general_additional_items, '$.general_purpose_number1') ELSE 0 END) AS general_purpose_number1
```

#### Solution:
Ensure that the JSON functions are correctly used and consider using `JSON_UNQUOTE` to avoid issues with JSON data types.

#### Updated Query:
```sql
SUM(CASE WHEN JSON_UNQUOTE(JSON_EXTRACT(drb.general_additional_items, '$.general_purpose_number1')) IS NOT NULL THEN JSON_UNQUOTE(JSON_EXTRACT(drb.general_additional_items, '$.general_purpose_number1')) ELSE 0 END) AS general_purpose_number1
```

---

### 4. **Deprecation of Certain Syntax**

#### Problem:
Some syntax elements that were valid in MySQL 5.7 may be deprecated or removed in MySQL 8.0, such as implicit joins without `JOIN` keywords.

#### Example:
```sql
SELECT * FROM table1, table2 WHERE table1.id = table2.id
```

#### Solution:
Use explicit `JOIN` syntax.

#### Updated Query:
```sql
SELECT * FROM table1 JOIN table2 ON table1.id = table2.id
```

---

### 5. **Changes in `GROUP BY` Handling**

#### Problem:
MySQL 8.0 enforces stricter compliance with SQL standards for `GROUP BY` clauses. Queries that do not include all non-aggregated columns in the `GROUP BY` clause may fail.

#### Example:
```sql
SELECT driver_no, SUM(work_time) FROM drive_rec_base GROUP BY driver_no
```

#### Solution:
Ensure that all columns in the `SELECT` statement that are not aggregated are included in the `GROUP BY` clause.

#### Updated Query:
```sql
SELECT driver_no, SUM(work_time) FROM drive_rec_base GROUP BY driver_no, office_no
```

---

## Conclusion

The migration from MySQL 5.7 to 8.0 necessitates careful review and modification of SQL queries to adhere to new syntax rules and improved behavior. By addressing the identified issues, the application will function correctly with the updated database version. 

It is recommended to run thorough tests after making the changes to ensure that all functionalities work as expected.