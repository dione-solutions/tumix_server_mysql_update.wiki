# SQL Compatibility Report for Migration from MySQL 5.7 to 8.0

## Overview
This report identifies potential SQL queries in the provided TypeScript code that may fail after migrating from MySQL version 5.7 to 8.0. The changes in MySQL 8.0 include stricter SQL syntax requirements and deprecations that can affect existing queries. Below are the identified issues and proposed solutions.

## Identified Issues

### 1. Parameter Binding Syntax
#### Issue
The current SQL query uses the parameter binding syntax `$parameter` which is not supported in Sequelize with MySQL version 8.0. The appropriate syntax for binding parameters in Sequelize is to use `?` as placeholders.

#### Example
**Current SQL Query:**
```sql
select
    vwb.*
from variable_work_base vwb
where
    vwb.office_no = $officeNo
    and vwb.deletedAt is null
```

**Proposed Update:**
Change the `$officeNo` to `?` and update the `bind` object accordingly:
```ts
const sql = `
select
    vwb.*
from variable_work_base vwb
where
    vwb.office_no = ?
    and vwb.deletedAt is null
`;
sequelize.query(sql, {
    type: QueryTypes.SELECT,
    replacements: [officeNo], // Use replacements array
    transaction: tran
})
```

### 2. Handling of `deletedAt` Column
#### Issue
If the `deletedAt` column is being used for soft deletes and the default value is set to `NULL`, it may not behave as expected if there are new settings regarding nullability in MySQL 8.0. Ensure the column is properly indexed and configured.

#### Example
**Current Code:**
```sql
and vwb.deletedAt is null
```

**Proposed Update:**
Ensure the `deletedAt` column is indexed and consider checking for its configuration in the database schema. If necessary, rewrite conditions to handle possible changes in null handling in MySQL 8.0. For example, utilizing `IS NULL` remains valid, but double-check the schema.

### 3. Use of `force: true`
#### Issue
Using the `force: true` option in deletion queries can lead to unintended consequences if not handled correctly. While this option is commented out in the provided code, it may be worth reviewing its necessity.

#### Example
```ts
// force: true, // 物理削除
```

**Proposed Update:**
If using `force: true` is essential for your application logic, ensure you understand the implications of physical deletion in MySQL 8.0 and confirm that the application logic accounts for it.

### 4. Transaction Handling
#### Issue
Ensure that your transaction handling is robust and aligns with any changes in transaction management in MySQL 8.0. If any new isolation levels or transaction behaviors have been introduced, it may affect your current implementation.

#### Proposed Update
Review transaction handling for any deprecated methods or parameters in Sequelize that may affect the transaction's effectiveness.

## Conclusion
To ensure compatibility with MySQL 8.0, the mentioned SQL queries require updates, particularly in the syntax of parameter bindings and handling of specific SQL constructs. It is recommended to thoroughly test each updated query in a staging environment to ensure they function as intended before deploying to production. 

### Next Steps
- Review and update the SQL queries as suggested.
- Conduct comprehensive testing to verify the changes.
- Monitor logs for any new warnings or errors post-migration.