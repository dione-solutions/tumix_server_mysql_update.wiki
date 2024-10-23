# SQL Query Compatibility Report for Migration from MySQL 5.7 to 8.0

## Overview
The migration from MySQL 5.7 to 8.0 introduces several changes that may affect existing SQL queries. This report identifies the failing SQL queries in the provided TypeScript code and outlines the necessary modifications to ensure compatibility with MySQL 8.0.

### 1. Query in `getMmPlace` Method

#### Failing SQL Query
```sql
SELECT
    q.cargo_no,
    clpFr.cargo_load_place_no from_cargo_load_place_no,
    clpFr.load_date from_load_date,
    clpTo.cargo_load_place_no to_cargo_load_place_no,
    clpTo.load_date to_load_date
FROM cargo q
JOIN cargo_load_place AS clpFr ON
    clpFr.cargo_no = q.cargo_no
    AND
    clpFr.cargo_load_place_no = (
        SELECT
            clpMIN.cargo_load_place_no
        FROM
            cargo_load_place clpMIN
        WHERE
            clpMIN.cargo_no = q.cargo_no
            AND
            clpMIN.load_place_type = 1
            AND
            ( clpMIN.deletedAt > NOW() OR clpMIN.deletedAt IS NULL )
        ORDER BY clpMIN.load_sort_no ASC
        LIMIT 1
    )
JOIN cargo_load_place AS clpTo ON
    clpTo.cargo_no = q.cargo_no
    AND
    clpTo.cargo_load_place_no = (
        SELECT
            clpMAX.cargo_load_place_no
        FROM
            cargo_load_place clpMAX
        WHERE
            clpMAX.cargo_no = q.cargo_no
            AND
            clpMAX.load_place_type = 2
            AND
            ( clpMAX.deletedAt > NOW() OR clpMAX.deletedAt IS NULL )
        ORDER BY clpMAX.load_sort_no DESC
        LIMIT 1
    )
WHERE q.cargo_no = $cargo_no
```

#### Issue
In MySQL 8.0, the handling of `deletedAt` checks might cause issues if the `deletedAt` column has a default value or if the column is not indexed properly. The query also uses `NOW()`, which may not behave as expected in certain contexts due to changes in time zone handling.

#### Suggested Modification
Replace the `NOW()` function with `CURRENT_TIMESTAMP`, and ensure that you handle the `deletedAt` check properly. Consider using a more explicit condition to avoid ambiguity.

#### Mocked Example
```sql
WHERE (clpMIN.deletedAt IS NULL OR clpMIN.deletedAt > CURRENT_TIMESTAMP)
```

### 2. Use of `paranoid` in Sequelize Queries

#### Failing Code Segment
```ts
const clpInfo = await CargoLoadPlace.findOne({
    where: {
        cargo_load_place_no: clpno,
    },
    paranoid: false,
});
```

#### Issue
The use of `paranoid: false` is generally fine, but if the table structure has changed (for example, the default behavior of soft deletes), you may need to ensure that your queries correctly account for this. 

#### Suggested Modification
Ensure that the model definition for `CargoLoadPlace` correctly reflects the `paranoid` option based on your application’s requirements. If you need to explicitly disable soft deletes, the current approach is valid. Otherwise, consider removing `paranoid: false`.

### 3. Handling of Transactions

#### Failing Code Segment
```ts
public static deleteOperationOrder(dispatchDate: Date, operationOrderData: OperationOrderData, tran: Transaction): Promise<boolean> {
    // ...
}
```

#### Issue
If the transaction handling has changed in Sequelize or the underlying MySQL database, ensure that transactions are correctly committed or rolled back. The provided code doesn’t seem to handle the transaction.

#### Suggested Modification
Make sure to use the `transaction` option in your queries to ensure that they are executed within the context of the transaction.

#### Mocked Example
```ts
await OperationOrder.destroy({
    where: {
        operation_order_no: oldi.operation_order_no,
    },
    transaction: tran, // Ensure the transaction is passed
});
```

### Conclusion
The migration from MySQL 5.7 to 8.0 may introduce several compatibility issues due to changes in SQL behavior, especially regarding date functions and soft delete handling. The suggested modifications should help ensure that the existing queries in the provided TypeScript code work correctly with the new database version. 

Test all changes in a development environment before deploying to production to ensure that the application behaves as expected.