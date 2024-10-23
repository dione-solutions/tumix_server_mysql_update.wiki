# Report on SQL Query Failures After Database Update from MySQL 5.7 to 8.0

## Overview

This report identifies potential issues in the provided TypeScript code that may arise from the transition of the SQL database from version 5.7 to version 8.0. The changes in MySQL's behavior, reserved keywords, and stricter SQL modes may affect the queries executed by the application.

## Identified Issues

### 1. `OperationSetting.create()`

#### Description of the Problem
The `create()` method is likely using an implicit transaction which can be affected by changes in strict SQL mode settings in MySQL 8.0. If `createValues` contains any non-nullable fields that are not provided, it may lead to an error due to stricter validation.

#### Mocked Example
Suppose `createValues` is missing a required field:
```ts
let createValues = {
    request_user_no: 1,
    operation_setting_date: null, // This might be a NOT NULL field
    shipping_request_no: 123,
    status_flag: define.CONCLUDE_FLAG.CONCLUDED,
    created_user_no: 1,
    created_office_no: 1,
    updated_user_no: 1
};
```

#### Suggested Update
Ensure that all required fields are provided in `createValues`. Consider adding validation before calling `create()`:
```ts
if (!createValues.operation_setting_date) {
    return reject(new Error("operation_setting_date is required."));
}
```

### 2. `OperationSetting.update()`

#### Description of the Problem
The `update()` call may fail if `operationSettingNo` is not found or if it is a reserved word in MySQL 8.0. Additionally, if `createValues` contains fields that are not present in the database schema, it will also cause an error.

#### Mocked Example
If `operationSettingNo` does not exist:
```ts
let operationSettingNo = 999; // Assuming this ID does not exist
```

#### Suggested Update
Add error handling to check if the update was successful and log a specific error if the record does not exist:
```ts
.then(result => {
    if (result[0] === 0) { // result[0] indicates the number of affected rows
        return reject(new Error("No record found to update."));
    }
    return resolve(result);
})
```

### 3. Reserved Keywords

#### Description of the Problem
If any fields in the `createValues` or identifiers used in the queries are reserved keywords in MySQL 8.0, this could lead to failures.

#### Mocked Example
If `status` is used as a field name:
```ts
let createValues = {
    request_user_no: 1,
    operation_setting_date: new Date(),
    shipping_request_no: 123,
    status: define.CONCLUDE_FLAG.CONCLUDED, // 'status' is a reserved keyword
    created_user_no: 1,
    created_office_no: 1,
    updated_user_no: 1
};
```

#### Suggested Update
Use backticks (`) to escape reserved keywords:
```ts
createValues["`status`"] = define.CONCLUDE_FLAG.CONCLUDED;
```

## Conclusion

The provided TypeScript code may encounter several issues when transitioning from MySQL 5.7 to 8.0 due to stricter validation, reserved keywords, and implicit transactions. Each identified issue requires careful consideration and adjustments to ensure compatibility with the new database version. Proper validation and error handling will enhance the robustness of the application and prevent runtime errors.