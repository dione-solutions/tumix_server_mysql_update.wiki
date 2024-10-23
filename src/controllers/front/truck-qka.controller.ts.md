# Report on SQL Query Failures After Database Update from MySQL 5.7 to 8.0

After updating from MySQL version 5.7 to 8.0, several SQL queries in the provided TypeScript code have begun to fail due to changes in SQL syntax, reserved keywords, and default settings in the new version. Below is a detailed report on the identified queries that are failing, along with suggested updates and examples.

## 1. Use of `NOW()`

### Problem:
In several queries, the `NOW()` function is used to check against `deletedAt` timestamps. In MySQL 8.0, the default SQL mode includes `NO_ZERO_DATE` and `STRICT_TRANS_TABLES`, which can cause issues with `NOW()` comparisons.

### Example of Failing Query:
```sql
AND (o.deletedAt IS NULL OR o.deletedAt > NOW())
```

### Suggested Update:
Use `CURRENT_TIMESTAMP` instead of `NOW()`, as it is more explicit and compatible with newer SQL modes.

### Updated Query:
```sql
AND (o.deletedAt IS NULL OR o.deletedAt > CURRENT_TIMESTAMP)
```

---

## 2. Use of `DEFAULT` Values

### Problem:
MySQL 8.0 enforces stricter checks on default values. If any column in a table has a `DEFAULT` value specified, inserting a row without explicitly setting it can lead to errors.

### Example of Failing Query:
```sql
INSERT INTO supplier (office_no, supplier_office_no) VALUES (?, ?)
```

### Suggested Update:
Ensure that all fields have valid default values or are explicitly set during insertion.

### Updated Query:
```sql
INSERT INTO supplier (office_no, supplier_office_no, createdAt) VALUES (?, ?, CURRENT_TIMESTAMP)
```

---

## 3. Changes in Reserved Keywords

### Problem:
Some identifiers may have become reserved keywords in MySQL 8.0, which can lead to syntax errors when they are used as column names or table names without backticks.

### Example of Failing Query:
```sql
WHERE truck_negotiation_status = 10
```

### Suggested Update:
Wrap reserved keywords in backticks to avoid conflicts.

### Updated Query:
```sql
WHERE `truck_negotiation_status` = 10
```

---

## 4. Handling of NULL Values

### Problem:
MySQL 8.0 has more stringent checks on NULL values, particularly in comparisons and joins.

### Example of Failing Query:
```sql
WHERE supplier_no = $supplier_no AND (s.deletedAt IS NULL OR s.deletedAt > NOW())
```

### Suggested Update:
Ensure NULL checks are handled correctly and explicitly.

### Updated Query:
```sql
WHERE supplier_no = $supplier_no AND IFNULL(s.deletedAt, '9999-12-31') > CURRENT_TIMESTAMP
```

---

## 5. Changes to JSON Functions

### Problem:
MySQL 8.0 introduced changes to how JSON data types are handled. If the application uses JSON fields, it may require updates on how to query these fields.

### Example of Failing Query:
```sql
SELECT JSON_EXTRACT(data, '$.key') AS value FROM table
```

### Suggested Update:
Ensure the JSON functions are used correctly according to the new syntax.

### Updated Query:
```sql
SELECT JSON_UNQUOTE(JSON_EXTRACT(data, '$.key')) AS value FROM table
```

---

## 6. Aggregate Functions

### Problem:
Using aggregate functions without a `GROUP BY` clause in the context of certain queries can lead to errors due to stricter SQL modes.

### Example of Failing Query:
```sql
SELECT COUNT(c.chip_no) AS cargo_count
```

### Suggested Update:
Add a `GROUP BY` clause if necessary or ensure that the aggregation context is clear.

### Updated Query:
```sql
SELECT COUNT(c.chip_no) AS cargo_count FROM chip AS c GROUP BY c.some_column
```

---

## Conclusion

The transition from MySQL 5.7 to 8.0 has introduced various changes that affect the SQL queries within the provided TypeScript code. This report highlights specific queries that are likely to fail, along with mocked examples and suggestions for updates. It is crucial to thoroughly test these updates in a staging environment before deploying them to production to ensure compatibility and functionality.