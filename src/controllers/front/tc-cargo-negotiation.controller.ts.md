# Report on SQL Query Failures After Database Upgrade from MySQL 5.7 to 8.0

## Overview
The transition from MySQL version 5.7 to 8.0 introduces several changes that may affect the SQL queries executed by the application. Below is a detailed analysis of potential issues in the provided TypeScript code, along with solutions and examples for updating the queries.

## Identified Issues and Solutions

### 1. **SQL Mode Changes**
MySQL 8.0 has a stricter default SQL mode compared to 5.7. This can lead to failures in cases where queries rely on deprecated features or behaviors.

#### **Example Problem**
Using `NULL` values or empty strings in comparisons or assignments may lead to unexpected results or errors due to stricter handling of `NULL` values.

#### **Mocked Example**
```sql
-- Original Query
SELECT * FROM cargo_negotiation WHERE cargo_negotiation_status = '';

-- Updated Query
SELECT * FROM cargo_negotiation WHERE cargo_negotiation_status IS NULL OR cargo_negotiation_status = '';
```

### 2. **Data Type Changes**
Certain data types may behave differently or have different defaults in MySQL 8.0.

#### **Example Problem**
The `JSON` data type has improved support in MySQL 8.0. If the code relies on string manipulation for JSON data, it may result in errors.

#### **Mocked Example**
```ts
// Original Code
const jsonString = JSON.stringify(rj);
await sequelize.query(`INSERT INTO notifications (data) VALUES ('${jsonString}')`);

// Updated Code
await sequelize.query(`INSERT INTO notifications (data) VALUES (:data)`, {
    replacements: { data: JSON.stringify(rj) }
});
```

### 3. **Deprecation of Certain Features**
MySQL 8.0 has deprecated certain features and functions that were available in 5.7.

#### **Example Problem**
Using certain aggregate functions or implicit conversion could lead to errors.

#### **Mocked Example**
```sql
-- Original Query
SELECT COUNT(*) FROM cargo_negotiation WHERE cargo_negotiation_status = 'active';

-- Updated Query
SELECT COUNT(*) FROM cargo_negotiation WHERE cargo_negotiation_status = CAST('active' AS CHAR);
```

### 4. **Transaction Handling**
Changes in transaction handling may lead to issues with rollback and error management.

#### **Example Problem**
The transaction rollback in the catch block may not behave as expected if the error is not properly handled.

#### **Mocked Example**
```ts
catch(e) {
    console.trace('ApplicationErrorStackTrace');
    console.dir(e);
    
    // Ensure rollback is awaited
    await t.rollback();

    var edata = {
        result: false,
        message: e.message
    }
    return res.send(edata);
}
```

### 5. **Character Set and Collation Changes**
MySQL 8.0 defaults to `utf8mb4` character set and `utf8mb4_0900_ai_ci` collation, which may affect string comparisons.

#### **Example Problem**
String comparisons might behave differently if the character set is not explicitly defined.

#### **Mocked Example**
```sql
-- Original Query
SELECT * FROM cargo_negotiation WHERE cargo_negotiation_name = 'Cargo A';

-- Updated Query
SELECT * FROM cargo_negotiation WHERE CONVERT(cargo_negotiation_name USING utf8mb4) = 'Cargo A';
```

## Conclusion
To ensure compatibility with MySQL 8.0, it is essential to review and update the SQL queries in the provided TypeScript code. The issues identified above may lead to failures, and the provided examples illustrate how to modify the queries to comply with the new database version. It is recommended to conduct thorough testing after implementing these changes to confirm that the application behaves as expected.