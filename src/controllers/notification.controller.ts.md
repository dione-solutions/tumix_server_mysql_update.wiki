# Report on SQL Query Failures Due to Database Upgrade

## Overview

After upgrading the SQL database from version 5.7 to 8.0, certain queries in the TypeScript code within `notification.controller.ts` may fail due to changes in SQL syntax, reserved keywords, or behavior. Below is a detailed analysis of potential issues in the code, along with suggestions for updates and examples.

## Identified Issues and Fixes

### 1. Use of `Promise` for Firestore Operations

#### Problem
The `notificationOffer` method uses a `Promise` to wrap Firestore's `set` operation. While this is generally acceptable, it can lead to confusion regarding the handling of asynchronous operations, particularly if the operation fails.

#### Fix
Instead of manually resolving the promise, use `async/await` syntax directly in the `notificationOffer` method.

#### Updated Code
```ts
async notificationOffer(fdb: FirebaseFirestore.Firestore, userNo: number): Promise<any> {
    let data = {
        time: new Date()
    }

    await fdb.collection('notification').doc("" + userNo).set(data);
}
```

### 2. `pararels` Method

#### Problem
The `pararels` method uses `Promise.all` in a way that may not handle errors properly. If one of the promises fails, the entire batch will fail, and you might lose valuable error information.

#### Fix
Consider using `Promise.allSettled` to handle multiple promises and log errors without breaking the entire operation.

#### Updated Code
```ts
async pararels(...promises: (() => Promise<any>)[]) {
    const results = await Promise.allSettled(promises.map(p => p()));
    results.forEach((result, index) => {
        if (result.status === 'rejected') {
            console.error(`Promise ${index} failed:`, result.reason);
        }
    });
}
```

### 3. Handling of Dates

#### Problem
In Firestore, dates are stored as timestamps. If the database schema or client library has changed in version 8.0, this could lead to issues when storing the `time` field.

#### Fix
Ensure that the date is stored as a Firestore `Timestamp` object.

#### Updated Code
```ts
import { Timestamp } from 'firebase-admin/firestore';

async notificationOffer(fdb: FirebaseFirestore.Firestore, userNo: number): Promise<any> {
    let data = {
        time: Timestamp.now()  // Use Firestore's Timestamp
    }

    await fdb.collection('notification').doc("" + userNo).set(data);
}
```

## Conclusion

The upgrade from SQL database version 5.7 to 8.0 has necessitated some changes in the TypeScript code related to Firestore operations. By addressing the asynchronous handling of promises, ensuring proper date handling, and improving error management, the code can be made more robust and compatible with the new database version. 

### Mocked Example

Here is how the updated `notificationOffer` method would look:

```ts
async notificationOffer(fdb: FirebaseFirestore.Firestore, userNo: number): Promise<any> {
    let data = {
        time: Timestamp.now()  // Correctly using Firestore's Timestamp
    }

    await fdb.collection('notification').doc("" + userNo).set(data);
}
```

With these changes, the code should function correctly with the upgraded database version, ensuring that notifications are saved as intended without issues.