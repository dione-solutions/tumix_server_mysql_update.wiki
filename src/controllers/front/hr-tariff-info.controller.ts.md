# SQL Update Report for TypeScript Code

## Overview

The provided TypeScript code interacts with a SQL database using Sequelize ORM. After upgrading from MySQL version 5.7 to 8.0, certain SQL queries may fail due to changes in SQL syntax, default configurations, and deprecated features. This report identifies potential issues in the code and provides solutions for each of the failing SQL queries.

---

## Identified Issues and Solutions

### 1. **Strict SQL Mode**

**Problem:**
MySQL 8.0 has stricter SQL modes enabled by default, including `STRICT_TRANS_TABLES` and `NO_ZERO_DATE`. This can lead to errors if any queries attempt to insert invalid or NULL values for non-nullable columns.

**Example of Failure:**
```ts
const values = {
    office_no: session.office_no,
    // other properties...
    created_user_no: session.user_no // If user_no is NULL, this will fail
};
const result = await TariffInfoMasterUtil.insert(values, tran);
```

**Solution:**
Ensure that all fields being inserted have valid, non-null values. You can perform checks before executing the insert.

**Mocked Example:**
```ts
const values = {
    office_no: session.office_no,
    tariff_name: rj.tariff_name || 'Default Tariff', // Provide a default value
    get_type: rj.get_type || 'default_type', // Ensure no null values
    // other properties...
    created_user_no: session.user_no || 0 // Fallback to a default user
};
```

---

### 2. **Reserved Keywords**

**Problem:**
Certain keywords may have become reserved in MySQL 8.0, leading to syntax errors in queries if they are used as column names or table names without proper escaping.

**Example of Failure:**
If `get_type` is a reserved keyword, then:
```sql
SELECT * FROM tariff_info WHERE get_type = 'some_value';
```

**Solution:**
Use backticks to escape any reserved keywords in SQL queries.

**Mocked Example:**
```ts
const result = await sequelize.query(`
    SELECT * FROM tariff_info WHERE \`get_type\` = :type
`, {
    replacements: { type: rj.get_type },
    transaction: tran
});
```

---

### 3. **Deprecation of `LIMIT` with `OFFSET`**

**Problem:**
While `LIMIT` and `OFFSET` are still supported, some queries might be affected by the deprecation of certain behaviors, particularly with regards to handling NULL values or ordering.

**Example of Failure:**
```ts
const result = await TariffInfoMasterUtil.select(session.office_no);
```

**Solution:**
Ensure that any `LIMIT` and `OFFSET` clauses are explicitly set and that NULL values are handled correctly.

**Mocked Example:**
```ts
const result = await sequelize.query(`
    SELECT * FROM tariff_info
    WHERE office_no = :office_no
    ORDER BY tariff_info_no
    LIMIT :limit OFFSET :offset
`, {
    replacements: { office_no: session.office_no, limit: 10, offset: 0 },
    transaction: tran
});
```

---

### 4. **Changes in JSON Handling**

**Problem:**
MySQL 8.0 improves JSON handling but may require updates in how JSON data is processed or queried.

**Example of Failure:**
If you are using JSON data types, ensure that you are utilizing the correct functions.

**Solution:**
Use the new JSON functions provided by MySQL 8.0.

**Mocked Example:**
```ts
const result = await sequelize.query(`
    SELECT JSON_UNQUOTE(JSON_EXTRACT(data, '$.key')) AS value
    FROM json_table
    WHERE id = :id
`, {
    replacements: { id: rj.id },
    transaction: tran
});
```

---

## Conclusion

After updating to MySQL 8.0, it is crucial to review and test all SQL queries for compatibility, especially concerning strict SQL modes, reserved keywords, and JSON handling. The above solutions should help mitigate the issues identified in the provided TypeScript code. Implementing these changes will ensure a smooth transition to the new database version.