# SQL Update Report for Cargo Negotiation Utility

## Overview

This report identifies potential issues in the TypeScript code due to the upgrade from MySQL version 5.7 to 8.0. The upgrade may introduce breaking changes, particularly in SQL syntax, reserved keywords, and functionalities. Below are the identified SQL queries that may cause issues, along with proposed solutions.

## Identified Issues and Solutions

### 1. **Reserved Keywords**

#### Problem:
In MySQL 8.0, certain keywords may now be reserved that were not in 5.7. For instance, the word `result` can cause conflicts if used as a column name without backticks.

#### Mock Example:
```sql
SELECT result FROM CargoNegotiation WHERE cargo_negotiation_no = 1;
```

#### Solution:
Wrap the column name in backticks to avoid conflicts with reserved keywords.

#### Updated Code:
```ts
updateValues["resutl_check_flag"] = define.RESULT_CHECK_FLAG.CHECKED; // Ensure this key does not conflict with reserved keywords.
```

### 2. **Strict SQL Mode**

#### Problem:
MySQL 8.0 enforces stricter SQL modes by default, which can lead to errors if any of the queries attempt to insert or update NULL values in non-nullable columns.

#### Mock Example:
```sql
INSERT INTO CargoNegotiation (cargo_no, cargo_negotiation_status) VALUES (NULL, NULL);
```

#### Solution:
Ensure all values being inserted or updated are properly validated and handle NULL cases before executing the query.

#### Updated Code:
```ts
if (!values["cargo_no"]) {
  return reject(new Error("cargo_no cannot be null"));
}
```

### 3. **InnoDB Default Settings**

#### Problem:
MySQL 8.0 uses a different default storage engine and may have different configurations regarding transactions and isolation levels. The `transaction` option in Sequelize may not behave as expected if not set correctly.

#### Mock Example:
```ts
await CargoNegotiation.update(createValues, {
  where: {
    cargo_no: cargoNo
  },
  transaction: t
});
```

#### Solution:
Ensure that the transaction is properly initiated and passed. Confirm that any transaction settings are compatible with InnoDB defaults.

#### Updated Code:
```ts
const t = await sequelize.transaction();
try {
  await CargoNegotiation.update(createValues, { where: { cargo_no: cargoNo }, transaction: t });
  await t.commit();
} catch (error) {
  await t.rollback();
  return reject(error);
}
```

### 4. **JSON Data Type Handling**

#### Problem:
If you are using JSON data types in your database, MySQL 8.0 has more stringent requirements on how JSON data is handled compared to 5.7. For example, trying to insert an invalid JSON string will cause an error.

#### Mock Example:
```sql
INSERT INTO CargoNegotiation (cargo_data) VALUES ('{invalid_json}');
```

#### Solution:
Ensure that any JSON data being inserted is valid and properly formatted.

#### Updated Code:
```ts
if (!isValidJSON(values["cargo_data"])) {
  return reject(new Error("Invalid JSON data"));
}
```

### 5. **Handling Multiple Rows in Updates**

#### Problem:
In MySQL 8.0, certain update queries may return unexpected results if they affect multiple rows. This can lead to confusion if the application logic assumes only one row is affected.

#### Mock Example:
```sql
UPDATE CargoNegotiation SET cargo_negotiation_status = 'CONCLUDED' WHERE cargo_no = 1;
```

#### Solution:
Check the number of affected rows to ensure that the expected number of rows were updated.

#### Updated Code:
```ts
const [affectedCount] = await CargoNegotiation.update(createValues, { where: { cargo_no: cargoNo } });
if (affectedCount === 0) {
  return reject(new Error("No rows updated"));
}
```

## Conclusion

The transition from MySQL 5.7 to 8.0 introduces several potential issues related to reserved keywords, stricter SQL modes, transaction handling, JSON data types, and row updates. The code snippets provided illustrate how to resolve these issues, ensuring compatibility with the new database version. It's crucial to test these changes in a staging environment before deploying them to production.