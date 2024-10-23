# SQL Compatibility Update Report for ShippingContractUtil

## Overview

Following the upgrade of the SQL database from version 5.7 to version 8.0, certain SQL queries in the `ShippingContractUtil` class may be failing due to changes in SQL syntax, reserved keywords, and strict SQL mode settings. This report identifies the potential issues in the code and provides solutions to update the queries accordingly.

## Identified Issues

### 1. Handling of Reserved Keywords

#### Problem
In MySQL 8.0, several new reserved keywords have been introduced. If any of the column names or table names in the `ShippingContract` model conflict with these reserved keywords, it may cause SQL errors.

#### Example
If the `createValues` object passed to `ShippingContract.create()` contains a key that is a reserved keyword (e.g., `select`, `order`, etc.), it could result in an SQL error.

#### Solution
To prevent issues with reserved keywords, ensure that all column names in the `createValues` object are escaped using backticks. For example:

```ts
createValues = {
    `order`: 'value', // Use backticks to escape
    // other properties
};
```

### 2. Strict SQL Mode

#### Problem
MySQL 8.0 has introduced stricter SQL modes by default. This means that certain operations that were previously allowed might now throw errors. For example, if there are any NULL values being inserted into non-nullable columns, it will cause an error.

#### Example
If the `createValues` object contains properties that are supposed to be non-nullable but are passed as `null`, it will fail.

#### Solution
Ensure that all required fields are populated before executing the insert or update operations. You can implement a validation check before the SQL operation:

```ts
public static createShippingContract(
    createValues: any,
    t: Transaction
): Promise<any> {
    // Validate createValues to ensure no null values for non-nullable fields
    if (!createValues.requiredField) {
        return Promise.reject(new Error('Required field is missing'));
    }
    // Proceed with the creation
}
```

### 3. Use of Promises

#### Problem
The use of Promises with `async/await` can lead to cleaner and more readable code. However, this does not directly relate to SQL compatibility but improves code maintainability.

#### Example
The current code uses nested `.then()` which can lead to callback hell.

#### Solution
Refactor the code to use `async/await` for better readability:

```ts
public static async createShippingContract(
    createValues: any,
    t: Transaction
): Promise<any> {
    try {
        const result = await ShippingContract.create(createValues, { transaction: t });
        return result;
    } catch (err) {
        console.trace('ApplicationErrorStackTrace');
        console.dir(err);
        throw err;
    }
}
```

## Conclusion

To ensure that the `ShippingContractUtil` class operates correctly with MySQL 8.0, the following actions should be taken:
1. Escape any potential reserved keywords in the `createValues` object.
2. Validate input data to ensure no null values are being inserted into non-nullable fields.
3. Refactor the code to use `async/await` for better readability and maintainability.

By implementing these changes, the code should function correctly with the updated MySQL database.