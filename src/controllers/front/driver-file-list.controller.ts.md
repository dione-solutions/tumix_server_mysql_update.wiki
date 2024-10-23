# Migration Report: SQL Query Updates for MySQL 8.0

## Overview
After migrating from MySQL version 5.7 to 8.0, several SQL queries in the TypeScript codebase have started to fail. This report identifies the problematic queries, describes the issues, and provides updated examples to ensure compatibility with MySQL 8.0.

## Identified Issues

### 1. **Use of `LIMIT` with Offset**
#### Problem:
In MySQL 8.0, the syntax for using `LIMIT` with an offset has changed. The previous syntax may lead to issues if not correctly formatted.

#### Original Query Example:
```sql
LIMIT :offset, :limit
```

#### Updated Query:
```sql
LIMIT :limit OFFSET :offset
```

#### Explanation:
In MySQL 8.0, it is recommended to use `LIMIT` followed by the number of rows to return and then `OFFSET` to specify the starting point. This change improves clarity and maintains compatibility with SQL standards.

---

### 2. **Use of `$` for Named Parameters**
#### Problem:
The use of `$` for named parameters (like `$cargo_load_place_no`) is not supported in MySQL 8.0. Instead, named parameters should be replaced with `:parameter_name`.

#### Original Query Example:
```sql
WHERE cl.cargo_load_place_no = $cargo_load_place_no
```

#### Updated Query:
```sql
WHERE cl.cargo_load_place_no = :cargo_load_place_no
```

#### Explanation:
Named parameters should be prefixed with a colon (`:`) to be correctly recognized by the Sequelize ORM when executing queries.

---

### 3. **Data Type Compatibility**
#### Problem:
MySQL 8.0 enforces stricter data type checks. For example, using a string where an integer is expected can lead to errors.

#### Original Query Example:
```sql
UPDATE field_shared SET Comment = $Comment WHERE field_shared_no = $field_shared_no
```

#### Updated Query:
Ensure the data types are consistent:
```sql
UPDATE field_shared SET Comment = :Comment WHERE field_shared_no = :field_shared_no
```

#### Explanation:
When binding parameters, make sure that the data types match what is expected in the database schema to avoid type mismatch errors.

---

### 4. **Usage of `now()` in SQL**
#### Problem:
The `now()` function may not behave as expected due to changes in how MySQL handles timezone settings.

#### Original Query Example:
```sql
updatedAt = now()
```

#### Updated Query:
```sql
updatedAt = CURRENT_TIMESTAMP
```

#### Explanation:
Using `CURRENT_TIMESTAMP` is preferred for better compatibility and clarity regarding the intent of retrieving the current timestamp.

---

### 5. **String Comparison in WHERE Clause**
#### Problem:
In MySQL 8.0, certain string comparison operations are case-sensitive by default.

#### Original Query Example:
```sql
WHERE fs.field_shared_no = $field_shared_no OR fs.field_shared_no IS NULL
```

#### Updated Query:
```sql
WHERE fs.field_shared_no = :field_shared_no OR fs.field_shared_no IS NULL COLLATE utf8_general_ci
```

#### Explanation:
If the comparison needs to be case-insensitive, explicitly set the collation to a case-insensitive option.

---

## Summary of Changes
Here’s a summary of the key changes needed for compatibility with MySQL 8.0:
1. Change the syntax for `LIMIT` with offsets.
2. Replace `$parameter` with `:parameter`.
3. Ensure data types are consistent with the database schema.
4. Use `CURRENT_TIMESTAMP` instead of `now()`.
5. Consider collation settings for string comparisons.

By implementing these updates, the SQL queries in the TypeScript code should function correctly with MySQL 8.0, ensuring consistent behavior and compatibility with the new version.