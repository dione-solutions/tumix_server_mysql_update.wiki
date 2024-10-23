# SQL Queries Compatibility Report: Migration from MySQL 5.7 to 8.0

## Overview
With the upgrade from MySQL 5.7 to 8.0, several SQL queries may fail due to changes in reserved keywords, stricter SQL syntax requirements, or new default behaviors. This report outlines the identified issues in the TypeScript code provided and recommends updates to ensure compatibility with MySQL 8.0.

---

## 1. Reserved Keywords

### Problem
MySQL 8.0 introduces new reserved keywords that may conflict with existing column names or identifiers in the database. For example, `JSON` and `GROUP` are now reserved keywords.

### Example
Suppose the `VariableWorkTermSettingUtil` uses a table with a column named `JSON`:

```sql
SELECT JSON FROM variable_work_base WHERE variable_work_base_no = :variable_work_base_no;
```

### Solution
To avoid conflicts with reserved keywords, you can escape identifiers using backticks. The updated query would look like:

```sql
SELECT `JSON` FROM variable_work_base WHERE variable_work_base_no = :variable_work_base_no;
```

### Action Required
Check all queries in the code for potential reserved keyword conflicts and escape them as necessary.

---

## 2. Default SQL Modes

### Problem
MySQL 8.0 has different default SQL modes compared to 5.7, which may affect how queries are processed. For instance, the `NO_ZERO_DATE` mode is enabled by default, which can cause issues if the code tries to insert invalid dates.

### Example
If the code attempts to insert a date like `0000-00-00`, it will fail with the new SQL mode.

```ts
const base_values = {
    start_day: "0000-00-00", // This will fail in MySQL 8.0
    end_day: "0000-00-00"
};
```

### Solution
Ensure that all date fields are valid before attempting to insert them. You may want to replace invalid dates with `null` or the current date.

```ts
const base_values = {
    start_day: rj.startDay || null,
    end_day: rj.endDay || null
};
```

### Action Required
Review the data being inserted into date fields and ensure they conform to valid date formats.

---

## 3. JSON Data Type Handling

### Problem
MySQL 8.0 has improved JSON handling, but if the code uses JSON improperly, it may lead to errors. For example, ensuring that the data being inserted into JSON columns is properly formatted is crucial.

### Example
Consider the following JSON data insertion:

```ts
const jsonData = { key: "value" };
await VariableWorkTermSettingUtil.insertJSONData(jsonData, tran);
```

### Solution
Ensure that the JSON data is properly serialized before insertion:

```ts
const jsonData = JSON.stringify({ key: "value" });
await VariableWorkTermSettingUtil.insertJSONData(jsonData, tran);
```

### Action Required
Check all instances where JSON data is being manipulated and ensure proper serialization/deserialization.

---

## 4. Changes to Aggregate Functions

### Problem
The behavior of aggregate functions may have changed in MySQL 8.0. For instance, using `COUNT()` with `DISTINCT` may yield different results if the underlying data has changed.

### Example
If the code uses:

```sql
SELECT COUNT(DISTINCT column_name) FROM table_name;
```

### Solution
Ensure you are aware of how the data has changed and whether the usage of `DISTINCT` is still appropriate.

### Action Required
Review all usages of aggregate functions and test them against the current data to ensure they produce the expected results.

---

## Conclusion
The migration from MySQL 5.7 to 8.0 requires careful consideration of reserved keywords, SQL modes, JSON handling, and aggregate functions. By implementing the suggested changes, the TypeScript code can be made compatible with the new database version. It is essential to thoroughly test all queries and data manipulations after making these updates to ensure smooth operation.