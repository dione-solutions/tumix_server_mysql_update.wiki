# Report on SQL Query Failures After Database Update from MySQL 5.7 to 8.0

## Overview

After upgrading from MySQL 5.7 to 8.0, certain SQL queries in the TypeScript codebase have started to fail. The following report identifies the queries affected, the nature of the issues, and recommended changes to ensure compatibility with MySQL 8.0.

## Issues and Solutions

### 1. **JSON Parsing and Handling**

**Problem:**  
In MySQL 8.0, the handling of JSON data types has been made stricter. If the incoming JSON is malformed or contains unexpected data types, it may cause queries to fail.

**Example of Current Code:**
```ts
let parseData = {};
if (req.body.requestJson) {
    parseData = JSON.parse(req.body.requestJson);
} else {
    parseData = req.body;
}
```

**Solution:**  
Ensure that the JSON being parsed is valid and handle potential parsing errors gracefully. You can use a try-catch block around the JSON parsing step.

**Updated Code:**
```ts
let parseData = {};
try {
    if (req.body.requestJson) {
        parseData = JSON.parse(req.body.requestJson);
    } else {
        parseData = req.body;
    }
} catch (error) {
    console.error('Invalid JSON:', error);
    return res.status(400).send({ error: 'Invalid JSON format' });
}
```

### 2. **Date Format Issues**

**Problem:**  
MySQL 8.0 has stricter requirements for date formats. In particular, the `YYYY-MM-DD` format is expected, and any deviation can cause errors.

**Example of Current Code:**
```ts
moment(rj.baseDate).format("YYYY-MM-DD");
```

**Solution:**  
Validate that `rj.baseDate` is a valid date and format it correctly before passing it to the query.

**Updated Code:**
```ts
const formattedDate = moment(rj.baseDate).isValid() ? moment(rj.baseDate).format("YYYY-MM-DD") : null;
if (!formattedDate) {
    return res.status(400).send({ error: 'Invalid date format' });
}
```

### 3. **Handling of NULL Values**

**Problem:**  
In MySQL 8.0, certain operations involving NULL values may behave differently, particularly with aggregate functions. Ensure that NULL values are handled correctly to avoid unexpected results.

**Example of Current Code:**
```ts
const values = {
    sales: rj.sales ? rj.sales : null,
    general_additional_items: rj.general_additional_items,
    updated_user_no: session.user_no,
};
```

**Solution:**  
Explicitly check for undefined or null values and handle them accordingly.

**Updated Code:**
```ts
const values = {
    sales: rj.sales !== undefined ? rj.sales : null,
    general_additional_items: rj.general_additional_items || null,
    updated_user_no: session.user_no,
};
```

### 4. **Deprecation of Certain SQL Functions**

**Problem:**  
Some SQL functions that were available in MySQL 5.7 may have been deprecated or altered in MySQL 8.0. For example, the behavior of `GROUP BY` and `ORDER BY` may have changed.

**Example of Current Code:**
```ts
const result = await DriveRecBaseUtil.selectProductivity(where);
```

**Solution:**  
Review the SQL queries in the `selectProductivity` method to ensure compliance with MySQL 8.0 standards. Adjust any deprecated functions or syntax.

**Mocked Example:**
```sql
SELECT employee_no, SUM(sales) AS total_sales
FROM productivity
WHERE office_no = :officeNo
GROUP BY employee_no
ORDER BY total_sales DESC; 
```

### 5. **Transaction Handling**

**Problem:**  
MySQL 8.0 has more robust transaction handling, and any improper use of transactions may lead to issues.

**Example of Current Code:**
```ts
return sequelize.transaction(async (tran: Transaction) => {
    // transaction logic
});
```

**Solution:**  
Ensure that transactions are properly committed or rolled back in case of errors. 

**Updated Code:**
```ts
await sequelize.transaction(async (tran: Transaction) => {
    try {
        // transaction logic
    } catch (error) {
        await tran.rollback();
        throw error;
    }
});
```

## Conclusion

The upgrade from MySQL 5.7 to 8.0 introduces several changes that may affect the existing SQL queries in the TypeScript controller. The recommendations outlined above should help mitigate issues related to JSON handling, date formats, NULL value handling, SQL function deprecations, and transaction management. Careful testing should be performed after making these adjustments to ensure that all functionality operates as expected.