# SQL Upgrade Report for `tc-cargo-register-file-import.controller.ts`

## Overview

After upgrading from MySQL version 5.7 to 8.0, certain SQL queries in the TypeScript codebase have started failing. This report identifies the problematic queries, describes the issues, and provides examples of how to fix them.

## Issues Identified

### 1. **Implicit Default Values and Strict SQL Mode**

**Problem:** MySQL 8.0 has stricter SQL modes by default. This affects how NULL values and default values are handled in queries. If a column does not allow NULLs and no default is provided, inserting a record without specifying a value for that column will raise an error.

**Example:**
```ts
await BatchFiles.update(
    {
        process_message: processMes,
        process_status: FILE_UPLOAD_STATUS_CODE.SUCCESS,
        list_created_cargo_no: list_created_cargo_no,
    },
    {
        where: {
            batch_file_no: batchFileNo
        },
        transaction: tran2
    }
);
```

**Fix:** Ensure that all columns in the `BatchFiles` model have default values defined or are explicitly handled in the query. 

**Updated Example:**
```ts
await BatchFiles.update(
    {
        process_message: processMes || "",  // Ensures a default value is provided
        process_status: FILE_UPLOAD_STATUS_CODE.SUCCESS,
        list_created_cargo_no: list_created_cargo_no || "", // Ensures a default value is provided
    },
    {
        where: {
            batch_file_no: batchFileNo
        },
        transaction: tran2
    }
);
```

### 2. **Removal of `sql_mode` Compatibility**

**Problem:** The removal of certain SQL modes in MySQL 8.0 (like `NO_ZERO_DATE`) can cause issues when dealing with date fields. Queries that previously accepted zero dates may now fail.

**Example:**
```ts
cargo.loads[index].load_date = loadDate1; // If loadDate1 is a zero date
```

**Fix:** Validate date values before assignment or set a default date.

**Updated Example:**
```ts
if (loadDate1 && validateUtil.isValidDate(String(loadDate1))) {
    cargo.loads[index].load_date = loadDate1;
} else {
    cargo.loads[index].load_date = new Date(); // Use current date as default
}
```

### 3. **Changes in JSON Functions**

**Problem:** MySQL 8.0 introduced changes in how JSON data types are handled. Queries that use JSON functions may now fail if they do not conform to the new standards.

**Example:**
```ts
const checkOffice: any = await CargoRegisterFileImportUtil.checkCooperateOffice(req.body.cooperate_no, t);
```

**Fix:** Ensure that the JSON data is properly formatted and use the appropriate JSON functions.

**Updated Example:**
```ts
const checkOffice: any = await CargoRegisterFileImportUtil.checkCooperateOffice(JSON.stringify(req.body.cooperate_no), t);
```

### 4. **Handling of `NULL` Values in Queries**

**Problem:** In MySQL 8.0, the handling of `NULL` values has become stricter. Queries that previously allowed `NULL` values may result in errors.

**Example:**
```ts
cargo.resources[0].truck_model_no = filterTruckModel[0].truck_model_no; 
```

**Fix:** Ensure that the value being assigned is not `NULL`. If it can be `NULL`, handle it appropriately.

**Updated Example:**
```ts
cargo.resources[0].truck_model_no = filterTruckModel.length > 0 ? filterTruckModel[0].truck_model_no : null; // Handle potential null
```

### 5. **Deprecation of Certain Functions**

**Problem:** Some SQL functions and features have been deprecated in MySQL 8.0. Queries using these functions will fail.

**Example:**
```sql
SELECT * FROM my_table WHERE my_column = IFNULL(some_value, 'default');
```

**Fix:** Replace deprecated functions with their recommended alternatives.

**Updated Example:**
```sql
SELECT * FROM my_table WHERE my_column = COALESCE(some_value, 'default'); // Use COALESCE instead of IFNULL
```

## Conclusion

The transition from MySQL 5.7 to 8.0 introduced several breaking changes that require adjustments in the SQL queries within the TypeScript codebase. By implementing the fixes outlined in this report, the affected queries should operate correctly in the new database version. It is essential to thoroughly test these changes to ensure compatibility and functionality.