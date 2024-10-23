# SQL Update Report for Cargo Utility

## Introduction

The transition from MySQL 5.7 to 8.0 has introduced several changes that may affect SQL queries in your TypeScript application. Below is an analysis of the SQL queries present in the `cargo.util.ts` file and the necessary updates to ensure compatibility with MySQL 8.0.

## 1. Cargo Creation Query

### Problem Description
The `createCargo` method uses the `Cargo.create()` function to insert new rows into the database. In MySQL 8.0, the default behavior regarding character sets and collations has changed, which may lead to insertion errors if the character set of the data does not match the database.

### Example
```ts
// Original Code
Cargo.create(createValues)
```

### Fix
Ensure that the data being inserted adheres to the correct character set and collation defined in the database. You may need to validate or convert the character set of the `createValues` before insertion.

### Updated Code Example
```ts
// Ensure createValues adheres to database character set
const sanitizedValues = sanitizeCharacterSet(createValues);
Cargo.create(sanitizedValues);
```

## 2. Cargo Update Query

### Problem Description
The `updateCargo` method uses `Cargo.update()` to modify existing records. In MySQL 8.0, changes to the SQL mode (like `STRICT_TRANS_TABLES`) may cause updates to fail if the new values violate constraints.

### Example
```ts
// Original Code
Cargo.update(createValues, { where: { cargo_no: cargoNo } });
```

### Fix
Ensure that `createValues` does not violate any constraints before attempting to update. You may need to check for null values or types that could lead to errors.

### Updated Code Example
```ts
// Validate createValues before updating
const validatedValues = validateUpdateValues(createValues);
Cargo.update(validatedValues, { where: { cargo_no: cargoNo } });
```

## 3. Cargo Find Query

### Problem Description
The `findCargo` method uses `Cargo.findOne()` to retrieve records. With MySQL 8.0, the default behavior regarding the handling of NULL values and deleted records may differ, especially with the introduction of the `NO_ZERO_DATE` SQL mode.

### Example
```ts
// Original Code
Cargo.findOne({ where: { cargo_no: cargoNo, deletedAt: null } });
```

### Fix
Ensure that the query correctly handles NULL values and that the `deletedAt` field is appropriately indexed. You may also need to revise how you check for deleted records, considering the new behavior.

### Updated Code Example
```ts
// Check for deleted records with proper handling
Cargo.findOne({
    where: {
        cargo_no: cargoNo,
        [Op.and]: [{ deletedAt: { [Op.is]: null } }]
    }
});
```

## Conclusion

The migration to MySQL 8.0 may introduce compatibility issues with existing queries. By ensuring that your SQL queries handle character sets, constraints, and NULL values properly, you can mitigate potential errors. Always validate inputs and keep your database schema in sync with application logic to avoid runtime exceptions.