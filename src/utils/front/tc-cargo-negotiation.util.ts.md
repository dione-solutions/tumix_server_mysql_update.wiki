# SQL Query Migration Report for TypeScript Code

## Overview
After upgrading the SQL database from version 5.7 to version 8.0, several SQL queries in the TypeScript code may fail due to changes in SQL syntax and features. This report identifies the failing queries, describes the problems, and provides solutions for updating them to be compatible with the new database version.

## Identified Issues and Solutions

### 1. Use of `CURRENT_TIMESTAMP`
#### Problem:
In the `readCargoNegotiationNotification` method, the code uses `sequelize.fn('CURRENT_TIMESTAMP')` to set the `read_datetime`. In MySQL 8.0, the behavior of `CURRENT_TIMESTAMP` can differ based on SQL mode settings.

#### Suggested Update:
Instead of using `sequelize.fn('CURRENT_TIMESTAMP')`, use the `new Date()` JavaScript function to set the current timestamp. This ensures compatibility regardless of SQL mode.

```ts
c_n_n.setDataValue('read_datetime', new Date());
```

### 2. `updatedAt` Field Comparison
#### Problem:
The comparison of `updatedAt` timestamps using `getTime()` may lead to issues if the timestamps are in different formats or if there are timezone discrepancies.

#### Suggested Update:
To ensure that both timestamps are in the same format, use `moment` for comparison. This will also handle any timezone issues that may arise.

```ts
const before_updatedAt = moment(rj.cargoNegotiation.updatedAt);
if (!moment(cargoNegotiation_res.updatedAt).isSame(before_updatedAt)) {
    throw new Error("501");
}
```

### 3. Handling of `updateAttributes`
#### Problem:
The commented code for `updateAttributes` in the `save` method is deprecated and may not be supported in Sequelize's latest versions. This could lead to failures when trying to execute this code.

#### Suggested Update:
Replace `updateAttributes` with the `update` method which aligns with the newer Sequelize API.

```ts
cargoNegotiation_res = await cargoNegotiation_res.update(rj.cargoNegotiation, { transaction: t });
```

### 4. Promise Handling in `updateCargoNegotiation`
#### Problem:
The `updateCargoNegotiation` method uses a promise but does not properly handle the resolution or rejection of the promise, which could lead to unhandled promise rejections.

#### Suggested Update:
Use async/await for better readability and to ensure proper error handling.

```ts
public static async updateCargoNegotiation(
    createValues: object,
    cargoNegotiationNo: number,
    t: Transaction
): Promise<any> {
    try {
        const result = await CargoNegotiation.update(createValues, {
            where: { cargo_negotiation_no: cargoNegotiationNo },
            transaction: t
        });
        return { result: result[0] > 0 };
    } catch (err) {
        console.trace('ApplicationErrorStackTrace');
        console.dir(err);
        throw new Error(err.message);
    }
}
```

### 5. Transaction Handling
#### Problem:
There is inconsistent handling of transactions, particularly in `save` and `updateCargoNegotiation` methods. If an error occurs, the transaction may not be rolled back, leading to data inconsistency.

#### Suggested Update:
Ensure that transactions are properly committed or rolled back in the event of an error. Use a try-catch block around transaction logic.

```ts
try {
    await t.commit();
} catch (err) {
    await t.rollback();
    throw err;
}
```

## Conclusion
The above changes should help in updating the SQL queries and methods to work correctly with MySQL 8.0. It is crucial to test each change thoroughly in a staging environment to ensure that all functionalities are preserved and that no new issues are introduced.