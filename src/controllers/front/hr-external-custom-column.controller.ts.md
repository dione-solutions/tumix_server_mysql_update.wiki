# SQL Migration Report: Updating Queries for MySQL 8.0 Compatibility

## Overview
The migration from MySQL 5.7 to 8.0 introduces several changes that can affect existing SQL queries. This report identifies potential issues in the provided TypeScript code and suggests updates to ensure compatibility with MySQL 8.0.

## Identified Issues

### 1. **SQL Mode Changes**
MySQL 8.0 has stricter SQL modes enabled by default. This can lead to issues with queries that rely on non-standard behaviors.

#### Problem
If any of the queries in `HrExternalCustomColumnUtil` utilize implicit data type conversions or rely on the default behavior of the SQL modes, they may fail.

#### Mocked Example
```sql
-- Old behavior in MySQL 5.7
SELECT * FROM external_custom_column WHERE office_no = '123'; -- Implicit conversion

-- New behavior in MySQL 8.0
SELECT * FROM external_custom_column WHERE office_no = CAST('123' AS UNSIGNED);
```

#### Solution
Explicitly cast values in queries to ensure compatibility with strict SQL modes. Review all queries in the `HrExternalCustomColumnUtil` for implicit conversions and update them accordingly.

---

### 2. **Removed `GROUP BY` Implicit Behavior**
In MySQL 8.0, the default behavior for `GROUP BY` has changed, and it now requires that all selected columns be either aggregated or listed in the `GROUP BY` clause.

#### Problem
If any queries include a `GROUP BY` clause without properly aggregating or listing all selected fields, they will fail.

#### Mocked Example
```sql
-- Old behavior in MySQL 5.7
SELECT office_no, COUNT(*) FROM external_custom_column GROUP BY office_no;

-- New behavior in MySQL 8.0
SELECT office_no, COUNT(*) FROM external_custom_column GROUP BY office_no, external_custom_column_name;
```

#### Solution
Audit all `GROUP BY` clauses in queries and ensure that all selected columns are either aggregated or included in the `GROUP BY` clause.

---

### 3. **Changes in Default Character Set**
MySQL 8.0 uses `utf8mb4` as the default character set. If the database or tables were created with a different character set, this can lead to issues with string comparisons and sorting.

#### Problem
If any queries perform string comparisons or sorting, they may yield different results due to character set differences.

#### Mocked Example
```sql
-- Old behavior in MySQL 5.7
SELECT * FROM external_custom_column WHERE external_custom_column_name = 'example';

-- New behavior in MySQL 8.0
SELECT * FROM external_custom_column WHERE external_custom_column_name COLLATE utf8mb4_general_ci = 'example';
```

#### Solution
Ensure that string comparisons in queries explicitly specify the desired character set or collation to prevent issues arising from character set changes.

---

### 4. **JSON Functions Changes**
MySQL 8.0 introduces new JSON functions and changes the behavior of existing ones. If the code interacts with JSON data types, it may require updates.

#### Problem
Functions like `JSON_UNQUOTE`, `JSON_EXTRACT`, etc., may have altered behavior in MySQL 8.0.

#### Mocked Example
```sql
-- Old behavior in MySQL 5.7
SELECT JSON_UNQUOTE(JSON_EXTRACT(data, '$.key')) FROM table;

-- New behavior in MySQL 8.0
SELECT JSON_UNQUOTE(data->'$.key') FROM table; -- New syntax
```

#### Solution
Review all JSON-related queries and update them to use the new syntax or functions as necessary.

---

## Conclusion
This report highlights several key areas that may cause SQL queries to fail after migrating from MySQL 5.7 to 8.0. Each identified issue should be addressed by auditing the corresponding code segments and updating queries accordingly. Testing should be conducted after making these changes to ensure that all functionalities work as expected with the new database version.