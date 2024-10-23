# Report on SQL Query Failures After Database Update from MySQL 5.7 to MySQL 8.0

## Overview
After updating the SQL database from version 5.7 to 8.0, several queries in the TypeScript code provided have begun to fail. This report identifies the specific queries that are problematic and suggests necessary modifications to ensure compatibility with MySQL 8.0.

## Identified Problems and Fixes

### 1. Query with `Cargo.findAll`
**Current Code:**
```ts
const cargos: Cargo[] = await Cargo.findAll(
    { where: { cargo_no: cargo_no }, transaction: t }
);
```

**Problem Description:**
In MySQL 8.0, certain default configurations regarding collation and character set can lead to stricter comparisons when querying. If `cargo_no` is defined with a different collation in the `Cargo` model than in the database, this could lead to no results being returned.

**Mocked Example:**
```sql
SELECT * FROM cargos WHERE cargo_no = '123';
```

**Proposed Fix:**
Ensure that the collation of `cargo_no` in the `Cargo` model matches the collation in the database. You may also want to explicitly set the collation in your query:
```ts
const cargos: Cargo[] = await Cargo.findAll(
    { 
        where: { 
            cargo_no: { [Op.eq]: cargo_no, collation: 'utf8mb4_general_ci' } 
        }, 
        transaction: t 
    }
);
```

### 2. Query with `CargoMaterial.findAll`
**Current Code:**
```ts
const c_ms = await CargoMaterial.findAll(
    { where: { cargo_no: cargo_no }, transaction: t }
);
```

**Problem Description:**
Similar to the first query, if `cargo_no` has a different collation or data type than expected in the `CargoMaterial` model, it may fail to return results.

**Mocked Example:**
```sql
SELECT * FROM cargo_materials WHERE cargo_no = '123';
```

**Proposed Fix:**
Ensure data types and collations are consistent. Use the same approach as above:
```ts
const c_ms = await CargoMaterial.findAll(
    { 
        where: { 
            cargo_no: { [Op.eq]: cargo_no, collation: 'utf8mb4_general_ci' } 
        }, 
        transaction: t 
    }
);
```

### 3. Query with `CargoLoadPlace.findAll`
**Current Code:**
```ts
const c_l_ps = await CargoLoadPlace.findAll(
    { where: { cargo_no: cargo_no }, transaction: t }
);
```

**Problem Description:**
If the `cargo_no` column in the `CargoLoadPlace` model has a different collation or if there are any changes in the table structure or indexing in MySQL 8.0, it may not return expected results.

**Mocked Example:**
```sql
SELECT * FROM cargo_load_places WHERE cargo_no = '123';
```

**Proposed Fix:**
Again, ensure the collation is explicitly stated:
```ts
const c_l_ps = await CargoLoadPlace.findAll(
    { 
        where: { 
            cargo_no: { [Op.eq]: cargo_no, collation: 'utf8mb4_general_ci' } 
        }, 
        transaction: t 
    }
);
```

### 4. Transaction Handling
**Current Code:**
```ts
await c_m_h.save({ transaction: t });
```

**Problem Description:**
In MySQL 8.0, transaction handling may be stricter, and if any part of the transaction fails, it may rollback without giving clear errors. This could lead to unhandled promise rejections.

**Proposed Fix:**
Wrap the transaction logic in a try-catch block to handle errors gracefully:
```ts
try {
    await c_m_h.save({ transaction: t });
} catch (error) {
    console.error('Error saving CargoMaterialHistory:', error);
    throw new Error('Transaction failed');
}
```

## Conclusion
The code needs to be updated to ensure that queries are compatible with MySQL 8.0. The main areas of concern are collation and transaction handling. By making these adjustments, the application should function correctly with the upgraded database version.