# SQL Query Compatibility Report for Migration from MySQL 5.7 to 8.0

## Overview
The migration from MySQL 5.7 to 8.0 introduces several changes that may affect the SQL queries in the provided TypeScript code. Below are the identified issues with specific queries, along with mocked examples and recommended updates to ensure compatibility.

---

## Identified Issues and Fixes

### 1. **Use of `GROUP_CONCAT` with `DISTINCT`**
**Problem:**
In MySQL 8.0, the behavior of `GROUP_CONCAT` with `DISTINCT` is more sensitive to the ordering of columns. If the `ORDER BY` clause is not explicitly defined, it may lead to unexpected results.

**Affected Queries:**
```sql
GROUP_CONCAT(DISTINCT
    CONCAT(
        material_m.material_name,
        ...
    )
    separator '、') AS cargo_material,
```

**Mocked Example:**
```sql
SELECT 
    GROUP_CONCAT(DISTINCT material_name) AS unique_materials 
FROM materials;
```

**Recommended Update:**
Add an explicit `ORDER BY` clause to ensure predictable results.
```sql
GROUP_CONCAT(DISTINCT
    CONCAT(
        material_m.material_name,
        ...
    )
    ORDER BY material_m.material_name
    SEPARATOR '、') AS cargo_material,
```

---

### 2. **Handling of `NULL` Values**
**Problem:**
MySQL 8.0 has stricter handling of `NULL` values in certain functions. Queries that do not handle `NULL` values properly may fail.

**Affected Queries:**
```sql
IFNULL(s_o.corporation_name, s.corporation_name) AS s_corporation_name,
```

**Mocked Example:**
```sql
SELECT IFNULL(column_name, 'default_value') FROM table_name;
```

**Recommended Update:**
Ensure that all `IFNULL` or `COALESCE` usages are properly structured to handle `NULL`.
```sql
COALESCE(s_o.corporation_name, s.corporation_name) AS s_corporation_name,
```

---

### 3. **Deprecation of `GROUP BY` Implicitness**
**Problem:**
MySQL 8.0 defaults to a more strict SQL mode that requires all selected columns in a `GROUP BY` to either be aggregated or listed in the `GROUP BY` clause.

**Affected Queries:**
```sql
SELECT column1, column2 FROM table_name GROUP BY column1;
```

**Mocked Example:**
```sql
SELECT id, name FROM users GROUP BY id;
```

**Recommended Update:**
Add all non-aggregated columns to the `GROUP BY` clause.
```sql
SELECT id, name FROM users GROUP BY id, name;
```

---

### 4. **Removal of `TIMESTAMP` Implicit Cast**
**Problem:**
MySQL 8.0 enforces stricter type checking. Implicit casting of `DATETIME` to `TIMESTAMP` in certain contexts may fail.

**Affected Queries:**
```sql
WHERE createdAt > NOW() - INTERVAL 1 DAY
```

**Mocked Example:**
```sql
SELECT * FROM orders WHERE order_date > NOW() - INTERVAL 1 DAY;
```

**Recommended Update:**
Ensure that both sides of the comparison are explicitly cast to the same type.
```sql
WHERE createdAt > CAST(NOW() AS DATETIME) - INTERVAL 1 DAY
```

---

### 5. **Deprecation of Certain Functions**
**Problem:**
Some functions and behaviors have been deprecated or modified in MySQL 8.0, such as `GROUP_CONCAT` exceeding the `group_concat_max_len` limit. If not handled, it could lead to truncated results.

**Affected Queries:**
```sql
SELECT GROUP_CONCAT(column_name) FROM table_name;
```

**Mocked Example:**
```sql
SELECT GROUP_CONCAT(column_name) FROM large_table;
```

**Recommended Update:**
Check the `group_concat_max_len` setting and adjust as necessary.
```sql
SET SESSION group_concat_max_len = 1000000; -- Adjust as needed
```

---

## Conclusion
The migration from MySQL 5.7 to 8.0 necessitates careful review and modification of SQL queries to ensure compatibility. By addressing the identified issues and implementing the recommended updates, the application should function correctly in the new database environment. 

Please review each affected query and apply the changes as needed. Testing in a staging environment before deploying to production is highly recommended to catch any additional compatibility issues.