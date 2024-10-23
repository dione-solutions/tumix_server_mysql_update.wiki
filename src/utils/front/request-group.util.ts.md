# SQL Query Update Report for MySQL 8.0 Compatibility

## Overview
The following report identifies the SQL queries within the TypeScript code that may fail due to changes in MySQL version 8.0. The changes in MySQL 8.0 include stricter SQL modes, changes to default character sets, and improvements in handling of NULL values. The queries identified below need to be updated to ensure compatibility with the new version.

---

## Identified Issues

### 1. Use of `GROUP_CONCAT` with NULL Handling

#### Problem
In MySQL 8.0, the behavior of `GROUP_CONCAT` can result in NULL values being treated differently. If any of the values being concatenated are NULL, the entire result may be NULL, which can lead to unexpected results.

#### Example
```sql
SELECT GROUP_CONCAT(c.item_short_name ORDER BY c.item_category_no)
FROM item_category c
WHERE c.item_category_no IS NULL;
```

#### Suggested Update
Ensure that NULL values are handled effectively when using `GROUP_CONCAT`. Use `COALESCE` to convert NULLs to an empty string or appropriate default value.

```sql
SELECT GROUP_CONCAT(COALESCE(c.item_short_name, '') ORDER BY c.item_category_no)
FROM item_category c
WHERE c.item_category_no IS NULL;
```

---

### 2. Use of `FIND_IN_SET` with NULL Values

#### Problem
The `FIND_IN_SET` function's behavior may be affected by NULL values in MySQL 8.0. If any of the values being searched are NULL, the result may be NULL, which can lead to unexpected filtering.

#### Example
```sql
WHERE FIND_IN_SET($item_category_no, pride_item_category_no)
```

#### Suggested Update
Add a check to ensure that the column being searched is not NULL before using `FIND_IN_SET`.

```sql
WHERE pride_item_category_no IS NOT NULL AND FIND_IN_SET($item_category_no, pride_item_category_no)
```

---

### 3. Use of `NOW()` in WHERE Conditions

#### Problem
The use of `NOW()` in WHERE conditions may lead to issues with the newer SQL modes that enforce stricter evaluation of date and time comparisons.

#### Example
```sql
WHERE (r.deletedAt > NOW() OR r.deletedAt IS NULL)
```

#### Suggested Update
Consider replacing `NOW()` with `CURRENT_TIMESTAMP` which is the preferred method in MySQL 8.0. Additionally, ensure that the `deletedAt` field is indexed for better performance.

```sql
WHERE (r.deletedAt > CURRENT_TIMESTAMP OR r.deletedAt IS NULL)
```

---

### 4. Handling of `$bind` Variables

#### Problem
The use of `$bind` variables may lead to confusion in MySQL 8.0, especially if the variable names conflict with reserved keywords or if they are not properly defined.

#### Example
```sql
WHERE office_no = $office_no
```

#### Suggested Update
Use a more explicit syntax for binding variables to avoid confusion. Sequelize allows for named parameters, so ensure that they are defined properly in the binding context.

```ts
const bind = {
    office_no: officeNo,
    request_group_no: requestGroupNo,
    // more bindings...
};

sequelize.query(sql, {
    type: QueryTypes.SELECT,
    bind: bind,
});
```

---

### 5. Changes in Default Character Set

#### Problem
MySQL 8.0 changes the default character set to `utf8mb4`. If the database or tables were created with the old default, this can lead to character set issues, especially with string comparisons.

#### Suggested Update
Ensure that all tables and columns are set to use `utf8mb4` for compatibility with MySQL 8.0. Update the database schema if necessary.

```sql
ALTER TABLE your_table_name CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

---

## Conclusion
The above updates are necessary to maintain compatibility with MySQL 8.0 and to ensure that the application behaves as expected. It is crucial to thoroughly test each query after making the suggested changes to verify that the expected results are returned.