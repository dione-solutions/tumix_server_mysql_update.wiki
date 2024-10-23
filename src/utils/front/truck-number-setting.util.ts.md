# Report on SQL Query Failures After Database Upgrade

## Introduction
After upgrading the SQL database from version 5.7 to version 8.0, several SQL queries in the TypeScript code located at `tumix_server/src/utils/front/truck-number-setting.util.ts` are failing. This report outlines the potential issues with the current queries and provides solutions to ensure compatibility with the new database version.

### Common Issues with MySQL 8.0
MySQL 8.0 introduced several changes that may affect existing queries, including:
- Changes in default authentication plugin.
- Changes in SQL mode that may affect how queries are executed.
- Deprecation of certain features and functions.

## Identified Failing Queries

### 1. Update Queries
#### Method: `updateTruckNumberSettingForRequestNo`
```typescript
TruckNumberSetting.update(updateValues, {
  where: {
    shipping_request_no: shippingRequestNo
  },
  transaction: tran
})
```
#### Problem:
The `updateValues` object may contain fields that are not properly validated or may use deprecated data types.

#### Solution:
Ensure that `updateValues` only contains valid fields as per the updated table schema. Validate the data types before the update.

#### Example:
```typescript
const updateValues = {
  shipping_request_no: shippingRequestNo, // Ensure this is a valid type
  // other fields...
};
```

### 2. Select Queries
#### Method: `getTruckNumberSettingForRequestNo`
```typescript
TruckNumberSetting.findOne({
  where: {
    shipping_request_no: shippingRequestNo
  },
  transaction: tran
})
```
#### Problem:
The `findOne` method may return null if no records are found, which could lead to TypeScript type errors when casting.

#### Solution:
Handle the case where no records are found to prevent runtime errors.

#### Example:
```typescript
const result = await TruckNumberSetting.findOne({
  where: {
    shipping_request_no: shippingRequestNo
  },
  transaction: tran
});
if (!result) {
  return null; // Handle no results found
}
return result as TruckNumberSetting;
```

### 3. Delete Queries
#### Method: `deleteTruckNumberSettingForContractNo`
```typescript
TruckNumberSetting.destroy({
  where: {
    shipping_contract_no: shippingContractNo
  }, transaction: tran
})
```
#### Problem:
If the `shipping_contract_no` does not exist, the delete operation may fail or return unexpected results.

#### Solution:
Check if the record exists before attempting to delete it.

#### Example:
```typescript
const existingRecord = await TruckNumberSetting.findOne({
  where: { shipping_contract_no: shippingContractNo }
});
if (!existingRecord) {
  throw new Error('Record not found for deletion');
}
await TruckNumberSetting.destroy({ where: { shipping_contract_no: shippingContractNo }, transaction: tran });
```

### 4. General Recommendations
- Review the SQL modes in MySQL 8.0. Ensure that your queries are compatible with the new default SQL modes.
- Check for any deprecated features that may have been used in your queries and update them accordingly.
- If using Sequelize, ensure you are using a version that is compatible with MySQL 8.0.

## Conclusion
The above methods and their respective issues must be addressed to ensure that the application functions correctly after the upgrade to MySQL 8.0. Proper validation, error handling, and adherence to the new SQL standards will be critical in maintaining the functionality of the application.