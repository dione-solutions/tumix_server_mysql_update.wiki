# Report on SQL Query Failures After Database Upgrade from MySQL 5.7 to 8.0

## Overview

After upgrading from MySQL version 5.7 to 8.0, several SQL queries in the `tc-history.controller.ts` file may fail due to deprecated features, changes in SQL syntax, or stricter SQL modes enforced in the newer version. The following sections outline potential issues and recommended fixes.

## Identified Problems

### 1. JSON Handling

In MySQL 8.0, JSON handling has been improved, and certain older methods of parsing or manipulating JSON may lead to unexpected behavior or errors. 

#### Example Issue
If the `requestJson` parameter is not a valid JSON string, `JSON.parse()` will throw an error, which will be caught in the catch block.

**Current Code:**
```ts
if (req.body.requestJson) {
    parseData = JSON.parse(req.body.requestJson)
} else {
    parseData = req.body
}
```

#### Recommended Fix
Ensure that the `requestJson` is a valid JSON string before parsing it. Consider using a try-catch block around `JSON.parse()`.

**Updated Code:**
```ts
if (req.body.requestJson) {
    try {
        parseData = JSON.parse(req.body.requestJson);
    } catch (e) {
        throw new Error("Invalid JSON format");
    }
} else {
    parseData = req.body;
}
```

### 2. Transaction Handling

MySQL 8.0 has stricter rules regarding transaction isolation levels and rollback behavior. Ensure that the transaction is correctly managed.

#### Example Issue
In the catch block, `t.rollback()` is called, but if the transaction is already rolled back or if there's an issue with the transaction itself, this might cause an error.

**Current Code:**
```ts
catch(e) {
    // ロールバックする。
    t.rollback()
}
```

#### Recommended Fix
Remove the explicit rollback call, as Sequelize handles transaction management automatically. Ensure proper error handling without trying to rollback an already rolled back transaction.

**Updated Code:**
```ts
catch(e) {
    console.trace('ApplicationErrorStackTrace');
    console.dir(e);
    
    var edata = {
        result: false,
        message: e.message
    }
    
    return res.send(edata);
}
```

### 3. SQL Modes and Data Type Handling

MySQL 8.0 enforces stricter SQL modes, which can affect how queries are executed, especially if they involve implicit data type conversions.

#### Example Issue
If any data types being passed to SQL queries are not explicitly defined or are incompatible, errors can occur.

**Current Code:**
```ts
return await TcHistoryUtil.saveTickCargoHistory(t, session, rj);
```

#### Recommended Fix
Ensure that the data types passed to the `saveTickCargoHistory` method are explicitly defined and match the expected SQL data types.

**Updated Code:**
```ts
private async tickCargoHistory(t: Transaction, session: Session, rj: any) {
    // Validate and convert data types if necessary
    const validatedData = this.validateData(rj);
    return await TcHistoryUtil.saveTickCargoHistory(t, session, validatedData);
}

private validateData(data: any): any {
    // Implement validation logic to ensure data types are correct
    return data; // Modify this to return validated data
}
```

## Conclusion

The upgrade from MySQL 5.7 to 8.0 necessitates careful consideration of JSON handling, transaction management, and data type validation in SQL queries. By implementing the recommended fixes, the code can be made compatible with the new database version, ensuring smooth operation and minimizing runtime errors. 

Always ensure to thoroughly test the application after making these changes to confirm that all functionalities work as expected.