# SQL Queries Update Report for MySQL 8.0 Compatibility

This report identifies potential issues in the provided TypeScript code when upgrading from MySQL 5.7 to 8.0. Changes in SQL syntax, reserved keywords, and default configurations in MySQL 8.0 may cause existing queries to fail. Each identified query is described, along with a suggested update and a mocked example.

## 1. ELT and FIELD Functions in Bulk Update

**Problem:**
The use of `ELT` and `FIELD` functions in the `bulkUpdateVariableWork` method may cause issues if the values being passed are not compatible with the new SQL mode settings introduced in MySQL 8.0.

**Current Query:**
```sql
update
    drive_rec_base
set
    variable_scheduled_over_time = ELT( FIELD( driving_no, :driving_nos ), :variable_scheduled_over_times )
    ...
where
    driving_no in( :driving_nos )
```

**Update Suggestion:**
Instead of using `ELT` and `FIELD`, consider using a `CASE` statement to avoid potential issues with NULLs and type mismatches.

**Updated Query:**
```sql
update
    drive_rec_base
set
    variable_scheduled_over_time = CASE 
        WHEN driving_no = :driving_nos[0] THEN :variable_scheduled_over_times[0]
        WHEN driving_no = :driving_nos[1] THEN :variable_scheduled_over_times[1]
        ...
    END
where
    driving_no in( :driving_nos )
```

**Mocked Example:**
```sql
SET @driving_nos = ['001', '002'];
SET @scheduled_times = ['10:00', '11:00'];

UPDATE drive_rec_base
SET variable_scheduled_over_time = CASE 
    WHEN driving_no = @driving_nos[0] THEN @scheduled_times[0]
    WHEN driving_no = @driving_nos[1] THEN @scheduled_times[1]
END
WHERE driving_no IN (@driving_nos);
```

---

## 2. Handling of NULL Values

**Problem:**
MySQL 8.0 has stricter handling of NULL values, which may affect queries that don't explicitly check for NULL.

**Current Code Snippet:**
```ts
const sql_res = await DriveRecBase.findAll({
    where: {
        driving_no: driving_nos,
        deletedAt: null
    },
    transaction: tran
});
```

**Update Suggestion:**
Ensure that NULL checks are done explicitly, especially if the `deletedAt` column might have NULL values.

**Updated Snippet:**
```ts
const sql_res = await DriveRecBase.findAll({
    where: {
        driving_no: driving_nos,
        [Op.or]: [
            { deletedAt: { [Op.is]: null } },
            { deletedAt: { [Op.eq]: undefined } }
        ]
    },
    transaction: tran
});
```

**Mocked Example:**
```sql
SELECT * FROM drive_rec_base
WHERE driving_no IN ('001', '002')
AND (deletedAt IS NULL OR deletedAt = '');
```

---

## 3. Default Character Set and Collation

**Problem:**
MySQL 8.0 defaults to `utf8mb4` character set and `utf8mb4_0900_ai_ci` collation. Queries that rely on a different character set or collation may behave unexpectedly.

**Current Query:**
```sql
SELECT * FROM some_table WHERE some_column = :some_value;
```

**Update Suggestion:**
Explicitly specify the character set and collation if necessary, especially when dealing with string comparisons.

**Updated Query:**
```sql
SELECT * FROM some_table 
WHERE CONVERT(some_column USING utf8mb4) = CONVERT(:some_value USING utf8mb4);
```

**Mocked Example:**
```sql
SELECT * FROM users 
WHERE CONVERT(username USING utf8mb4) = CONVERT('testuser' USING utf8mb4);
```

---

## 4. Reserved Keywords

**Problem:**
Certain keywords are reserved in MySQL 8.0 that might not have been in 5.7. If any of the column names or table names conflict with reserved keywords, it will cause a query failure.

**Example of Potential Conflict:**
If `order` is used as a column name, it will conflict with the SQL `ORDER BY` clause.

**Update Suggestion:**
Enclose identifiers in backticks to avoid conflicts with reserved keywords.

**Updated Query:**
```sql
SELECT `order`, `value` FROM `table` WHERE `order` = :order;
```

**Mocked Example:**
```sql
SELECT `order`, `value` FROM `transactions` WHERE `order` = 10;
```

---

## Conclusion

The migration from MySQL 5.7 to 8.0 introduces several potential issues that need to be addressed. Each identified problem has been explained, and suggested updates have been provided. Testing these updates in a development environment is crucial before deploying them to production to ensure compatibility and functionality.