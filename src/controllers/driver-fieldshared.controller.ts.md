# SQL Query Update Report for MySQL 8.0 Compatibility

## Overview
Following the upgrade from MySQL 5.7 to 8.0, certain SQL queries in the TypeScript code have begun to fail. The following report outlines the specific queries that are problematic, why they are failing, and how they should be updated to ensure compatibility with MySQL 8.0.

## Identified Issues

### 1. **Access Token Validation**
#### Query:
```ts
var driverNo = await DriverDaoUtil.checkAccessToken(accessToken);
```
#### Problem:
If the `accessToken` is invalid, the query might return `null`, leading to potential issues. In MySQL 8.0, the handling of `NULL` values and conditions has become stricter.

#### Solution:
Ensure that the check for the access token explicitly handles the possibility of returning `null`. Update the method to log errors and provide clear feedback.

```ts
if (!driverNo) {
    Logger.error("Invalid access token");
    return resolve(new ApplicationError(ApplicationError.MSG_INVALID_ACCESS_TOKEN).responseSend(res));
}
```

### 2. **Length Check on Results**
#### Query:
```ts
if (cargoLoadPlaceResult.length != 1) {
```
#### Problem:
In MySQL 8.0, certain configurations might lead to unexpected results, especially with multiple rows or empty results.

#### Solution:
Use a more explicit check and throw a clear error message when the expected result is not met.

```ts
if (!Array.isArray(cargoLoadPlaceResult) || cargoLoadPlaceResult.length !== 1) {
    return resolve({ result: 1, error: "指定された積地卸地データがありません。" });
}
```

### 3. **Creating New Entries**
#### Query:
```ts
var res = await DriverDaoUtil.createFieldShared(dataValues, { transaction: tran });
```
#### Problem:
In MySQL 8.0, certain defaults may change, such as the handling of auto-increment fields or default values for new records.

#### Solution:
Make sure to explicitly define all necessary fields in `dataValues` and handle potential errors when inserting records.

```ts
var dataValues = {
    office_no: driverInfo.office_no,
    driver_no: driverNo,
    cargo_load_place_no: cargoLoadPlaceNo,
    comment: comment,
    created_at: new Date(), // Ensure all required fields are set
};

try {
    var res = await DriverDaoUtil.createFieldShared(dataValues, { transaction: tran });
} catch (error) {
    Logger.error("Failed to create field shared: " + error);
    return resolve({ result: 2, error: "Failed to create entry." });
}
```

### 4. **Updating Records**
#### Query:
```ts
var updateFieldSharedResult = await DriverDaoUtil.updateFieldShared(fieldSharedNo, comment);
```
#### Problem:
MySQL 8.0 enforces stricter checks on the update operations, especially when it comes to the existence of the record being updated.

#### Solution:
Add validation to ensure that the record exists before attempting to update it.

```ts
if (!fieldSharedNo) {
    return resolve({ result: 1, error: "Missing field shared number." });
}
```

### 5. **Deleting Records**
#### Query:
```ts
var deleteFieldSharedResult = await DriverDaoUtil.deleteFieldShared(fieldSharedNo);
```
#### Problem:
Similar to updates, delete operations must check for the existence of the record.

#### Solution:
Add a check to confirm that the record exists before performing the delete operation.

```ts
if (!filedSharedAndFilesResult.length) {
    return resolve({ result: 1, error: "No data found for deletion." });
}
```

## Mocked Example of Updated Queries

### Example for Creating a New Entry
```ts
async function createEntry(dataValues, transaction) {
    try {
        const result = await DriverDaoUtil.createFieldShared(dataValues, { transaction });
        return result;
    } catch (error) {
        Logger.error("Error creating entry: " + error);
        throw new ApplicationError("Failed to create entry.");
    }
}

// Usage
const dataValues = {
    office_no: driverInfo.office_no,
    driver_no: driverNo,
    cargo_load_place_no: cargoLoadPlaceNo,
    comment: comment,
    created_at: new Date(),
};

await createEntry(dataValues, tran);
```

## Conclusion
The transition from MySQL 5.7 to 8.0 introduces stricter validation and error handling requirements. Each identified issue has been addressed with specific solutions to ensure compatibility and robustness of the SQL queries. By implementing these changes, the application should function correctly with the updated database version.