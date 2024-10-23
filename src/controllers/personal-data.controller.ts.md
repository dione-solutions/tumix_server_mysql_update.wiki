# Report on SQL Query Failures After Upgrade from MySQL 5.7 to 8.0

## Overview

The code in `personal-data.controller.ts` interacts with a MySQL database using Sequelize ORM. Following the upgrade from MySQL version 5.7 to 8.0, certain SQL queries are likely to have broken due to deprecations, changes in default behaviors, and stricter SQL modes in the new version. This report identifies potential issues within the SQL logic and suggests necessary changes.

## Identified Problems and Solutions

### 1. Use of `findByPk`

**Problem Description:**
The method `findByPk` is used to retrieve a record by its primary key. If the primary key is not found, it returns `null`. In MySQL 8.0, if strict SQL mode is enabled (which is the default), the handling of `null` values may lead to unexpected behaviors.

**Code Segment:**
```ts
const office = await Office.findByPk(rj.office_no, { transaction: tran });
if (!office) {
    throw new Error("Cannot find office");
}
```

**Solution:**
Ensure that the application gracefully handles the case where the primary key does not exist, and consider logging or handling this scenario more explicitly.

**Mocked Example:**
```ts
if (!office) {
    console.error(`Office with ID ${rj.office_no} not found.`);
    throw new ApplicationError("Office not found"); // Use a custom application error for better error handling
}
```

### 2. Transaction Rollback Handling

**Problem Description:**
In the catch block of the transaction, the code calls `tran.rollback()`, but this is not necessary in Sequelize as it automatically rolls back the transaction if an error is thrown. Explicitly calling `rollback()` can lead to issues.

**Code Segment:**
```ts
tran.rollback();
throw new ApplicationError(e.message);
```

**Solution:**
Remove the explicit rollback call. Rely on Sequelize's error handling to manage transaction rollbacks.

**Mocked Example:**
```ts
catch (e) {
    console.trace("ApplicationErrorStackTrace");
    console.dir(e);
    throw new ApplicationError(e.message); // Just throw the error without calling rollback
}
```

### 3. Use of `await` in Promise Constructor

**Problem Description:**
The `maskPersonalData` method wraps the logic in a new Promise, but it already returns a promise from the async function. This can lead to unnecessary complexity and potential issues with error handling.

**Code Segment:**
```ts
return new Promise(async (resolve, reject) => {
    try {
        // logic...
    } catch (err) {
        reject(err);
    }
});
```

**Solution:**
Refactor the function to remove the unnecessary Promise constructor. Since the function is already async, it will return a promise.

**Mocked Example:**
```ts
private async maskPersonalData(rj: any, session: any, tran: Transaction): Promise<number> {
    try {
        // logic...
        return 1; // Return the appropriate value directly
    } catch (err) {
        console.trace("ApplicationErrorStackTrace");
        console.dir(err);
        throw err; // Throw the error to be handled by the calling function
    }
}
```

### 4. Handling SQL Modes

**Problem Description:**
MySQL 8.0 introduces stricter SQL modes by default. If any queries are relying on behaviors from 5.7 that are now invalid (e.g., implicit conversions, or certain types of joins), they may fail.

**Solution:**
Review all SQL queries executed within the `PersonalDataUtil` methods for compatibility with MySQL 8.0. Update any queries that might be affected by stricter SQL modes, such as:

- Avoiding implicit conversions.
- Ensuring that all columns in a `GROUP BY` clause are either aggregated or listed.

**Mocked Example:**
If you have a query like:
```sql
SELECT name, COUNT(*) FROM users GROUP BY name
```
Make sure all selected columns are either aggregated or in the `GROUP BY` clause:
```sql
SELECT name, COUNT(*) as user_count FROM users GROUP BY name
```

## Conclusion

After updating the code as suggested above, it should be better suited to function correctly with MySQL 8.0. It is crucial to test all SQL queries thoroughly after making these adjustments to ensure that they behave as expected under the new database version. Additionally, consider reviewing the entire application for any other SQL interactions that may be affected by the upgrade.