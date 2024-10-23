# Report on SQL Query Failures after MySQL Update from 5.7 to 8.0

## Overview
The TypeScript code provided interacts with a MySQL database using Sequelize ORM. After the upgrade from MySQL 5.7 to 8.0, certain SQL queries may fail due to deprecated features, stricter SQL modes, or changes in default configurations. This report identifies potential issues in the code and suggests modifications to ensure compatibility with MySQL 8.0.

## Identified Issues and Suggested Fixes

### 1. JSON Parsing and Handling
**Problem:** In MySQL 8.0, stricter handling of JSON data types may cause errors if the data is not properly formatted. The code attempts to parse JSON from the request body, which could lead to issues if the input is malformed.

**Example:**
```ts
if (req.body.requestJson) {
    parseData = JSON.parse(req.body.requestJson);
}
```

**Suggested Fix:** Validate and sanitize the JSON input before parsing. Consider using a try-catch block around the JSON parsing to handle potential errors gracefully.

**Updated Code:**
```ts
try {
    if (req.body.requestJson) {
        parseData = JSON.parse(req.body.requestJson);
    } else {
        parseData = req.body;
    }
} catch (error) {
    console.error("Invalid JSON input:", error);
    return res.status(400).send({ error: "Invalid JSON format" });
}
```

### 2. Use of Reserved Keywords
**Problem:** In MySQL 8.0, certain keywords may become reserved or have different meanings. The column names used in the SQL queries must be checked against the reserved keywords list.

**Example:**
```ts
const values = {
    allowance_unit: rj[i].allowance_unit,
    allowance_qty: rj[i].allowance_qty,
    allowance_amount: rj[i].allowance_amount,
    allowance_amount_autoset: rj[i].allowance_amount_autoset
}
```

**Suggested Fix:** Enclose column names in backticks if they are reserved keywords. This prevents syntax errors when executing the query.

**Updated Code:**
```ts
const values = {
    'allowance_unit': rj[i].allowance_unit,
    'allowance_qty': rj[i].allowance_qty,
    'allowance_amount': rj[i].allowance_amount,
    'allowance_amount_autoset': rj[i].allowance_amount_autoset
}
```

### 3. Transaction Handling
**Problem:** The transaction handling in Sequelize may not conform to the stricter transaction management in MySQL 8.0. Ensure that the transaction is correctly committed or rolled back after execution.

**Example:**
```ts
return sequelize.transaction(async (tran: Transaction) => {
    // Transaction logic
});
```

**Suggested Fix:** Ensure that the transaction is properly managed with error handling. If an error occurs, the transaction should be rolled back.

**Updated Code:**
```ts
try {
    await sequelize.transaction(async (tran: Transaction) => {
        // Perform operations
    });
} catch (error) {
    console.error("Transaction failed:", error);
    return res.status(500).send({ error: "Transaction error" });
}
```

### 4. Sequelize Query Methods
**Problem:** The methods used in `SalaryAllowanceUtil` may be outdated or incompatible with MySQL 8.0. Ensure that the methods used for queries are up-to-date and compatible.

**Example:**
```ts
const result = await SalaryAllowanceUtil.selectByDriver(tran, session.office_no, rj.driver_no, rj.month);
```

**Suggested Fix:** Review the implementation of `selectByDriver` and other utility functions to ensure they use the correct Sequelize syntax and methods compatible with MySQL 8.0.

### Conclusion
The upgrade from MySQL 5.7 to 8.0 may lead to various issues in SQL queries and transaction handling. The above modifications aim to address the identified problems, ensuring that the codebase is compatible with the new database version. Testing should be conducted after implementing these changes to ensure that all functionalities work as expected.