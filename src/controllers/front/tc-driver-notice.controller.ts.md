# SQL Query Update Report for MySQL 8.0 Compatibility

## Overview

After updating from MySQL 5.7 to 8.0, certain SQL queries and behaviors may no longer operate as expected due to changes in default settings, reserved keywords, and stricter SQL modes. This report identifies potential issues in the provided TypeScript code and suggests updates to ensure compatibility with MySQL 8.0.

### Identified Issues

1. **Use of `returning` in `bulkCreate`**
   - **Problem**: In MySQL 8.0, the behavior of returning fields after an insert operation might differ from 5.7. If the `returning` option is not handled correctly, it may lead to unexpected results or errors.
   - **Example**:
     ```ts
     const attachedFileInfos = await AttachedFileInfo.bulkCreate(uploadFiles.map(file => {
         return {
             file_name: file.name,
             file_ext: file.ext,
             file_address: file.path,
             created_office_no: data.office_no,
             created_user_no: session.user_no,
             updated_user_no: session.user_no,
         };
     }), { returning: true, transaction: transaction });
     ```
   - **Solution**: Ensure that the model and database support the `returning` clause and adjust the query if necessary. If returning is not supported, consider fetching the data via a separate query after the insertion.

2. **Handling of Reserved Keywords**
   - **Problem**: MySQL 8.0 introduced new reserved keywords. If any of the field names in your queries are now reserved keywords, it will cause syntax errors.
   - **Example**: If `user` is part of a field name, it needs to be quoted.
     ```ts
     created_user_no: session.user_no,
     ```
   - **Solution**: Check the list of reserved keywords in MySQL 8.0 and quote any field names that are now reserved using backticks. For example, change `created_user_no` to ``` `created_user_no` ```. 

3. **Strict SQL Mode**
   - **Problem**: MySQL 8.0 has stricter SQL modes enabled by default. If there are any implicit conversions or invalid data types being inserted, this could lead to errors.
   - **Example**: Inserting a string into a numeric field.
   - **Solution**: Review the data types being passed in, and ensure they match the expected schema. For example, ensure that `session.user_no` is indeed a number.

4. **Implicit Transactions**
   - **Problem**: If the transaction handling is not explicitly defined, MySQL 8.0 may enforce stricter rules around transactions.
   - **Example**: The transaction rollback may not behave as expected if the transaction is not set up correctly.
   - **Solution**: Ensure that all queries within the transaction are properly managed and rollback is handled explicitly in case of an error.

### Mocked Example of Updates

Here’s a mocked example demonstrating how to update the `bulkCreate` and handle reserved keywords:

```ts
const attachedFileInfos = await AttachedFileInfo.bulkCreate(uploadFiles.map(file => {
    return {
        file_name: file.name,
        file_ext: file.ext,
        file_address: file.path,
        created_office_no: data.office_no,
        created_user_no: session.user_no, // Ensure this is a number
        updated_user_no: session.user_no, // Ensure this is a number
    };
}), { returning: true, transaction: transaction }).catch(err => {
    console.error('Error in bulkCreate:', err);
    throw new ApplicationError('Database insert failed');
});
```

### Conclusion

To ensure compatibility with MySQL 8.0, it is essential to review the SQL queries and their handling in the TypeScript code. The suggested updates focus on addressing potential issues related to reserved keywords, transaction handling, and strict SQL modes. Testing these changes in a controlled environment before deployment is also recommended to ensure that all functionality works as intended.