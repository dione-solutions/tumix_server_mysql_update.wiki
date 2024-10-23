# SQL Query Update Report for Migration from MySQL 5.7 to 8.0

## Overview
The provided TypeScript code interacts with a MySQL database using Sequelize. Following the upgrade from MySQL 5.7 to 8.0, certain SQL queries may fail due to changes in SQL syntax, reserved words, or behavior of functions. This report identifies these issues and provides updates for each failing SQL query.

---

## 1. SQL Query in `getMmPlace` Method

### Problem Description
The following SQL query in the `getMmPlace` method may fail due to changes in how MySQL handles the `NOW()` function in version 8.0, specifically regarding its use with the `deletedAt` field in the `WHERE` clause.

### Original Query Segment
```sql
AND ( clpMIN.deletedAt > NOW() OR clpMIN.deletedAt IS NULL )
```

### Issues
- The `NOW()` function could behave differently in version 8.0, particularly with respect to time zones or default values.
- If `deletedAt` is a `DATETIME` column, comparing it with `NOW()` directly may lead to unexpected results if the time zone settings are not properly handled.

### Suggested Update
Replace `NOW()` with `CURRENT_TIMESTAMP`, which is more standard and less prone to issues related to time zones.

### Updated Query Segment
```sql
AND ( clpMIN.deletedAt > CURRENT_TIMESTAMP OR clpMIN.deletedAt IS NULL )
```

---

## 2. Use of `$` for Bind Parameters

### Problem Description
The use of `$parameter` style for bind parameters in Sequelize may not be compatible with MySQL 8.0. The preferred syntax is to use `?` placeholders and pass the parameters in an array.

### Original Query Segment
```sql
where q.cargo_no = $cargo_no
```

### Issues
- The `$` syntax for parameter binding may not be recognized, leading to syntax errors.

### Suggested Update
Change the bind parameter syntax to use `?` placeholders.

### Updated Query Segment
```sql
where q.cargo_no = ?
```

### Updated Binding in Sequelize Call
```ts
const bind = [cargoNo];
```

### Updated Sequelize Query Call
```ts
sequelize.query(sql, {
  type: QueryTypes.SELECT,
  replacements: bind,
})
```

---

## 3. Use of `paranoid: false`

### Problem Description
While the `paranoid` option is still supported, its behavior with soft deletes may change in version 8.0. Ensure that the `deletedAt` column is correctly indexed and that the soft delete logic aligns with the new behavior.

### Suggested Update
Review the logic that employs the `paranoid` option to ensure it aligns with the intended behavior after the update.

### Example Update
If the logic relies heavily on soft deletes, consider explicitly checking for non-null values in the `deletedAt` column where necessary.

---

## Summary of Changes

1. **Replace `NOW()` with `CURRENT_TIMESTAMP`** in the `getMmPlace` method.
2. **Change bind parameter syntax from `$cargo_no` to `?`** and use `replacements` in the Sequelize query call.
3. **Review the use of `paranoid: false`** and ensure it aligns with the intended soft delete behavior.

---

## Conclusion
These updates should help resolve compatibility issues arising from the migration from MySQL 5.7 to 8.0. It is recommended to thoroughly test the application after making these changes to ensure all functionalities work as expected.