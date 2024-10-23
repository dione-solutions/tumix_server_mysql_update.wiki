# Report on SQL Queries Update for MySQL 8.0 Compatibility

## Overview

After upgrading from MySQL 5.7 to 8.0, certain SQL queries and constructs may fail due to changes in SQL syntax and behavior. This report identifies the failing segments of the TypeScript code provided and suggests necessary modifications to ensure compatibility with MySQL 8.0.

## Identified Issues and Fixes

### 1. Parameter Binding in SQL Queries

**Problem:**
In the provided SQL queries, the parameter binding syntax uses `$parameterName`, which is not supported by MySQL 8.0. Instead, the standard `?` placeholder should be used for positional parameters.

**Affected Queries:**
- `select` method
- `selectGeneralSetting` method

**Mocked Example Before:**
```sql
select 
    tariff_info_no,
    office_no,
    tariff_name,
    get_type,
    axis_count,
    axis1_item,
    axis1_type,
    axis2_item,
    axis2_type,
    explanation
from 
    tariff_info_master
where 
    office_no = $officeNo
    and deletedAt is null
```

**Updated Example:**
```sql
select 
    tariff_info_no,
    office_no,
    tariff_name,
    get_type,
    axis_count,
    axis1_item,
    axis1_type,
    axis2_item,
    axis2_type,
    explanation
from 
    tariff_info_master
where 
    office_no = ?
    and deletedAt is null
```

**Updated Code:**
```ts
sequelize.query(sql, {
    type: QueryTypes.SELECT,
    replacements: [ officeNo ],
});
```

### 2. Use of `deletedAt` Field

**Problem:**
If the `deletedAt` field is used for soft deletes, ensure that the column is indexed properly to avoid performance issues. While this isn't a direct syntax error, it's a best practice that could lead to performance degradation with larger datasets in MySQL 8.0.

**Recommendation:**
- Ensure the `deletedAt` field is indexed.
- Review the database schema to confirm that soft delete operations remain efficient.

### 3. `destroy` Method Usage

**Problem:**
In MySQL 8.0, the default behavior of the `destroy` method might change due to stricter foreign key constraints. Ensure that cascading deletes are properly handled in your Sequelize model definitions.

**Mocked Example Before:**
```ts
TariffInfoMaster.destroy({
    where: {
        tariff_info_no: tariff_info_no,
    },
    transaction: t
})
```

**Recommendation:**
- If foreign key constraints are present, ensure that the model is set up to handle cascading deletes appropriately. Otherwise, explicitly handle related records before deletion.

### 4. General Recommendations

- **Database Compatibility:** Regularly check for deprecations or changes in MySQL 8.0 documentation that may affect your application.
- **Testing:** After making the required changes, thoroughly test all queries to ensure they function as expected with the updated database version.
- **Performance Monitoring:** Monitor query performance after the upgrade to identify any potential bottlenecks or issues arising from the changes.

## Conclusion

The transition from MySQL 5.7 to 8.0 requires careful attention to SQL syntax and behavior adjustments. The identified issues primarily revolve around parameter binding and potential performance impacts from soft deletes. Implementing the recommended changes will ensure that the application functions correctly and efficiently with MySQL 8.0.