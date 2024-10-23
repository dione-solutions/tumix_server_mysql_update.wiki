# SQL Query Update Report for Migration from MySQL 5.7 to 8.0

This report identifies SQL queries in the provided TypeScript code that may fail due to changes in MySQL from version 5.7 to 8.0. Each identified query includes a description of the issue and a proposed solution.

## 1. Use of `$` Bind Variables

### Problem Description
In MySQL 8.0, the use of named parameters with a dollar sign (`$`) for binding variables has been deprecated. The code currently uses this syntax in several queries.

### Affected Queries
- `deckSelectDayOffOffice`
- `selectOperationStartDateTimeline`
- `getUnsetDriverInfo`
- `selectOneDriverWorkingTime`
- `checkTeamNo`

### Example of Original Query
```sql
SELECT
  vacation_no,
  vacation_date
FROM
  vacation
WHERE
      office_no = $officeNo
  AND driver_no = $driverNo
  AND vacation_date BETWEEN $startDay AND $lastDay
  AND vacation_type = 1
  AND (deletedAt IS NULL OR deletedAt > now())
ORDER BY 
  vacation_date
```

### Proposed Update
Change the bind variable syntax from `$variableName` to `:variableName`. Here’s the updated query:

```sql
SELECT
  vacation_no,
  vacation_date
FROM
  vacation
WHERE
      office_no = :officeNo
  AND driver_no = :driverNo
  AND vacation_date BETWEEN :startDay AND :lastDay
  AND vacation_type = 1
  AND (deletedAt IS NULL OR deletedAt > now())
ORDER BY 
  vacation_date
```

### Updated Code Example
```ts
sequelize.query(sql, {
  type: QueryTypes.SELECT,
  bind: {
    officeNo: sessionInfo.office_no,
    driverNo: driverNo,
    startDay: startDay,
    lastDay: lastDay
  },
  transaction: tran
})
```

---

## 2. Use of `now()` Function

### Problem Description
In MySQL 8.0, the `now()` function can behave differently in certain contexts, especially when used in comparisons with `deletedAt`. It's advisable to replace `now()` with `CURRENT_TIMESTAMP` for clarity and consistency.

### Affected Queries
- All queries that check for `deletedAt > now()`

### Example of Original Query
```sql
AND (deletedAt > now() OR deletedAt IS NULL)
```

### Proposed Update
Replace `now()` with `CURRENT_TIMESTAMP`:

```sql
AND (deletedAt > CURRENT_TIMESTAMP OR deletedAt IS NULL)
```

### Updated Code Example
```sql
AND (o.deletedAt IS NULL OR o.deletedAt > CURRENT_TIMESTAMP) 
```

---

## 3. Handling of JSON Data Types

### Problem Description
MySQL 8.0 has improved support for JSON data types, including functions for manipulating JSON data. If any of the models utilize JSON types, ensure that queries are compatible with the new JSON functions.

### Affected Queries
- Any queries that involve JSON fields in your models.

### Proposed Update
Review and utilize the appropriate JSON functions provided in MySQL 8.0, such as `JSON_EXTRACT`, `JSON_UNQUOTE`, etc.

### Updated Code Example
If working with JSON fields:
```sql
SELECT JSON_UNQUOTE(JSON_EXTRACT(column_name, '$.key')) AS key_value
FROM table_name
WHERE condition
```

---

## 4. Comparison of `deletedAt` Field

### Problem Description
In MySQL 8.0, the handling of `NULL` values and comparisons may have changed. Ensure that the logic comparing `deletedAt` fields continues to work as intended.

### Affected Queries
- All queries checking the `deletedAt` field.

### Example of Original Query
```sql
AND (deletedAt > now() OR deletedAt IS NULL)
```

### Proposed Update
Ensure that the logic is correctly handling `NULL` comparisons:

```sql
AND (deletedAt IS NULL OR deletedAt > CURRENT_TIMESTAMP)
```

### Updated Code Example
```sql
AND (dr.deletedAt IS NULL OR dr.deletedAt > CURRENT_TIMESTAMP)
```

---

## Conclusion

The provided TypeScript code contains several SQL queries that need to be updated for compatibility with MySQL 8.0. The most significant changes involve the syntax for binding variables, the use of `now()`, and ensuring comparisons with `deletedAt` fields are correctly handled. Following the proposed updates will help ensure that the application functions correctly after the database upgrade.