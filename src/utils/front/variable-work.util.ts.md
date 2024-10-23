# SQL Compatibility Report for Migration from MySQL 5.7 to 8.0

## Overview
This report identifies segments of TypeScript code that contain SQL queries, which have failed due to the migration from MySQL version 5.7 to 8.0. Each identified issue will be described, along with a mocked example and guidance on how to update the SQL queries to ensure compatibility with the new database version.

### 1. Parameter Binding in Raw SQL Queries

#### Problem
In the `select` method, the SQL query uses `$officeNo` for parameter binding. MySQL 8.0 has introduced stricter rules for named parameters. Instead of using `$parameterName`, you should use `:parameterName`.

#### Code Segment
```ts
const sql = `
select
    vwb.*
from variable_work_base vwb
where
    vwb.office_no = $officeNo
    and vwb.deletedAt is null
`;
```

#### Mocked Example
**Old Query:**
```sql
SELECT * FROM variable_work_base vwb WHERE vwb.office_no = $officeNo AND vwb.deletedAt IS NULL;
```

**Updated Query:**
```sql
const sql = `
select
    vwb.*
from variable_work_base vwb
where
    vwb.office_no = :officeNo
    and vwb.deletedAt is null
`;
```

#### Update
Change the SQL query in the `select` method to use `:officeNo` instead of `$officeNo`.

### 2. Potential Issues with `destroy` Method

#### Problem
The `destroy` method calls in the deletion functions (`deleteBase`, `deleteSpecificPeriod`, `deleteMonthly`, `deleteSchedule`) may not inherently fail, but you should ensure that the Sequelize ORM is fully compatible with MySQL 8.0. If using the `force` option, ensure that the database settings allow for such operations. MySQL 8.0 has introduced changes to the way foreign key constraints and cascading deletes are handled.

#### Code Segment
```ts
VariableWorkBase.destroy({
    where: {
        variable_work_base_no: variableWorkBaseNo,
        office_no: officeNo
    },
    transaction: t
});
```

#### Mocked Example
**Old Query:**
```sql
DELETE FROM variable_work_base WHERE variable_work_base_no = :variableWorkBaseNo AND office_no = :officeNo;
```

**Updated Query:**
The delete operation remains the same if no foreign key issues arise. However, check your database schema for any changes in foreign key constraints.

#### Update
No changes are needed in the deletion methods unless there are schema changes. Always verify that your database schema supports the delete operations without constraint violations.

### Summary of Changes

1. **Change Parameter Binding**: Update all raw SQL queries to use `:parameterName` syntax instead of `$parameterName`.
2. **Verify Deletion Methods**: Review the deletion methods to ensure they comply with any new constraints or settings introduced in MySQL 8.0.

## Conclusion
By making these changes, the SQL queries in your TypeScript code should be compatible with MySQL version 8.0. Please ensure that you thoroughly test the updated queries to confirm that they execute without errors in the new database environment.