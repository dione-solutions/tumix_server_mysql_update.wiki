# SQL Compatibility Issues Report: Migration from MySQL 5.7 to 8.0

## Overview
After upgrading from MySQL version 5.7 to 8.0, several SQL queries in the TypeScript code provided have started failing. The migration introduces changes in SQL syntax, reserved keywords, and stricter SQL mode settings, which can lead to compatibility issues. This report identifies the segments of the code that are failing, describes the problem, and provides a mocked example of how to update the queries to comply with the new database version.

## Identified Issues

### 1. Use of Reserved Keywords
#### Problem
In MySQL 8.0, some previously allowed column names or identifiers may now be reserved keywords or have different meanings. For example, `file` and `type` may be reserved keywords depending on the context. 

#### Affected Code
```ts
ManagementFile.findAll({
  where: {
    management_file_type: fileInfoType,
    // other conditions
  }
});
```

#### Suggested Fix
To avoid conflicts with reserved keywords, enclose the identifiers in backticks.
```ts
ManagementFile.findAll({
  where: {
    `management_file_type`: fileInfoType,
    // other conditions
  }
});
```

### 2. `deletedAt` Handling with Strict SQL Mode
#### Problem
With MySQL 8.0, strict SQL mode is enabled by default. This means that queries that try to insert or update NULL values into non-nullable columns will fail. If any of the `deletedAt` fields are not nullable, queries that set `deletedAt: null` will cause issues.

#### Affected Code
```ts
FileInfo.findAll({
  where: {
    deletedAt: null
  }
});
```

#### Suggested Fix
Instead of checking for `null`, consider using a different approach to indicate that a record is active. For example, you may introduce a boolean `is_deleted` column.
```ts
FileInfo.findAll({
  where: {
    is_deleted: false // assuming `is_deleted` is a new column
  }
});
```

### 3. Implicit Data Type Conversion
#### Problem
MySQL 8.0 is stricter about implicit data type conversions, which may lead to errors if there are type mismatches. Ensure that the types of variables match the expected types in the database.

#### Affected Code
```ts
pictureInfo = await FileUploadUtil.searchManagementFileInfo(
  notice_no,
  defines.MANAGEMENT_FILE_TYPE.NOTICE
);
```

#### Suggested Fix
Ensure that `notice_no` is explicitly cast to the expected type, if necessary.
```ts
pictureInfo = await FileUploadUtil.searchManagementFileInfo(
  Number(notice_no), // Explicitly converting to a number
  defines.MANAGEMENT_FILE_TYPE.NOTICE
);
```

### 4. Changes in JSON Functions
#### Problem
MySQL 8.0 introduced changes in how JSON functions handle data. If any functions related to JSON are used in the queries, they may need to be updated.

#### Affected Code
Not explicitly shown in the provided code, but if any JSON functions are used in other parts of the application, they might fail due to changes in syntax or behavior.

#### Suggested Fix
Review the documentation for the JSON functions being used and update the syntax accordingly.

## Conclusion
The migration from MySQL 5.7 to 8.0 introduces several compatibility issues that could affect the functioning of the application. The suggested changes aim to address these issues by updating the SQL queries to comply with the new version. It is recommended to run a thorough test suite after applying these changes to ensure that all functionalities are working as expected. 

By implementing these fixes, the application should be able to interact seamlessly with the upgraded MySQL database.