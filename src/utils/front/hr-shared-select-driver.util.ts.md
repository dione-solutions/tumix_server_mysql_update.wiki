# SQL Migration Report: Updating Queries for MySQL 8.0 Compatibility

This report identifies potential issues in the provided TypeScript code, which contains SQL queries that may fail due to changes in MySQL from version 5.7 to 8.0. The focus is on the query within the `selectdriverSelect` method of the `HrSharedSelectDriverUtil` class.

## Identified Issues

### 1. Use of Double Quotes for String Literals

**Problem:**
In MySQL 8.0, using double quotes (`"`) for string literals can lead to issues because they are interpreted as identifiers by default. This can cause SQL queries to fail if they expect string values.

**Affected Segment:**
```sql
AND cit.setting_key = "EMPLOYEE_GROUP"
```

**Suggested Update:**
Replace double quotes with single quotes to ensure that the string is interpreted correctly.

**Updated Query Example:**
```sql
AND cit.setting_key = 'EMPLOYEE_GROUP'
```

### 2. Handling of NULL Values

**Problem:**
In MySQL 8.0, the behavior of certain functions and comparisons involving NULL values may have changed. It is crucial to ensure that NULL checks are explicitly stated to avoid unexpected results.

**Affected Segment:**
```sql
AND cit.deletedAt IS NULL
```

**Suggested Update:**
While this condition is already correctly checking for NULL values, ensure that any other similar conditions throughout the application are also explicitly defined.

**Updated Query Example:**
```sql
AND cit.deletedAt IS NULL
```
(No change needed, but should be verified in other parts of the codebase.)

### 3. Use of IN Clause with Parameter Replacement

**Problem:**
When using the `IN` clause with parameter replacement, MySQL may not handle the array directly as expected in version 8.0. Instead, it might be necessary to format the parameter properly.

**Affected Segment:**
```sql
AND d.driver_no IN( :driverNos )
```

**Suggested Update:**
Instead of passing an array directly, convert the array to a comma-separated string for the SQL query.

**Updated Query Example:**
```ts
const driverNosString = driverNos.join(',');
const sql = `
...
AND d.driver_no IN( ${driverNos.length > 0 ? driverNosString : 'NULL'} )
...
`;
```

### 4. Transaction Handling

**Problem:**
While not directly related to SQL syntax, ensure that any transaction handling conforms to the updated standards in MySQL 8.0, especially if using transaction isolation levels differently.

**Suggested Update:**
Review how transactions are managed in your application, ensuring that they are correctly implemented with the new database version. This might not require code changes but is essential to verify.

## Conclusion

The provided SQL query in the `HrSharedSelectDriverUtil` class requires a few updates to ensure compatibility with MySQL 8.0. The main changes involve replacing double quotes with single quotes for string literals, ensuring NULL checks are explicit, and transforming the `driverNos` array into a properly formatted string for the `IN` clause. 

After making these updates, the query should function correctly under MySQL 8.0. It is also recommended to review the entire codebase for similar patterns to ensure comprehensive compatibility with the new database version.