# Report on SQL Query Failures After Database Upgrade from MySQL 5.7 to 8.0

## Overview
The code provided interacts with a MySQL database using Sequelize ORM. After upgrading from MySQL 5.7 to 8.0, certain SQL queries may fail due to deprecated features, stricter SQL mode settings, or changes in default behaviors. This report identifies potential issues and provides guidance on how to resolve them.

## Identified Issues and Solutions

### 1. **Strict SQL Mode and Default Values**
MySQL 8.0 has stricter SQL mode settings, which can lead to errors when inserting or updating records with NULL values for fields that do not allow NULLs.

#### Example:
```ts
await BatchFiles.update(
    {
        process_message: processMes,
        process_status: FILE_UPLOAD_STATUS_CODE.SUCCESS,
        list_created_cargo_no: list_created_supplier_no,
    },
    {
        where: {
            batch_file_no: batchFileNo
        },
        transaction: tran2
    }
);
```

#### Problem:
If `list_created_cargo_no` is null and the column in the database is defined as `NOT NULL`, this query will fail.

#### Solution:
Ensure that all fields being updated can accept NULL values or provide default values.

#### Updated Example:
```ts
await BatchFiles.update(
    {
        process_message: processMes,
        process_status: FILE_UPLOAD_STATUS_CODE.SUCCESS,
        list_created_cargo_no: list_created_supplier_no || defaultValue, // defaultValue should be defined
    },
    {
        where: {
            batch_file_no: batchFileNo
        },
        transaction: tran2
    }
);
```

### 2. **Changes in String Comparison and Collation**
MySQL 8.0 has introduced more stringent rules regarding string comparison, especially with regards to character set and collation.

#### Example:
```ts
let processMes = result.success + "###" + result.fail + "@@@";
```

#### Problem:
If `result.success` or `result.fail` is not properly sanitized or if there are collation issues, it may lead to unexpected behavior or errors.

#### Solution:
Ensure that string comparisons and concatenations are done with the correct character set and collation.

#### Updated Example:
```ts
let processMes = String(result.success) + "###" + String(result.fail) + "@@@";
```

### 3. **Deprecation of Certain Query Syntaxes**
Some syntaxes or methods may have been deprecated or changed in the newer version.

#### Example:
```ts
const batchFileNo = await SupplierRegisterFileImportUtil.saveBatchFiles(user_no, batchFilesValues, tran);
```

#### Problem:
If `saveBatchFiles` relies on deprecated Sequelize methods or raw SQL queries that have changed, it may cause runtime errors.

#### Solution:
Review the `saveBatchFiles` method within `SupplierRegisterFileImportUtil` for deprecated methods or SQL syntax and update them.

#### Updated Example:
```ts
// Example revision might look like this
await BatchFiles.create({
    file_name: batchFilesValues.file_name,
    // other fields...
}, { transaction: tran });
```

### 4. **Transaction Handling with Sequelize**
The way transactions are handled may have changed, and it is essential to ensure that they are committed or rolled back correctly.

#### Example:
```ts
await sequelize.transaction(async (tran: Transaction) => {
    // Transaction operations
});
```

#### Problem:
If any of the operations inside the transaction fail, it may not roll back correctly, leaving the database in an inconsistent state.

#### Solution:
Ensure that you are explicitly handling transaction commits and rollbacks where necessary.

#### Updated Example:
```ts
const result = await sequelize.transaction(async (tran: Transaction) => {
    try {
        // Transaction operations
    } catch (error) {
        await tran.rollback();
        throw error;
    }
});
```

### 5. **Handling Deprecation of Certain Functions**
Certain Sequelize functions may have been deprecated, and their usage should be updated.

#### Example:
```ts
const result = await SupplierRegisterFileImportUtil.batchSupplierRegist(dataArr, suppliers, t, session, fileInfo.file_info_no, cooperateType);
```

#### Problem:
If `batchSupplierRegist` uses deprecated Sequelize methods, this could lead to runtime errors.

#### Solution:
Review and refactor the `batchSupplierRegist` method to use the latest Sequelize methods.

#### Updated Example:
```ts
// Ensure you are using the latest methods
const result = await BatchFiles.bulkCreate(dataArr, { transaction: t });
```

## Conclusion
After upgrading to MySQL 8.0, it is crucial to review and update the SQL queries and Sequelize methods in the codebase. The issues identified above are common problems that may arise due to stricter SQL modes, deprecated methods, and changes in transaction handling. By carefully reviewing and updating the code as suggested, you can ensure compatibility with MySQL 8.0 and maintain the functionality of your application.