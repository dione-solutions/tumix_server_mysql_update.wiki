# SQL Query Update Report for TypeScript Code

## Overview
The provided TypeScript code interacts with a SQL database using Sequelize ORM. Following the upgrade from MySQL version 5.7 to version 8.0, certain SQL queries may fail due to changes in SQL syntax, reserved keywords, or deprecated features. This report identifies these potential issues and provides solutions to update the code accordingly.

## Identified Issues and Solutions

### 1. Use of `destroy` with `truncate`
**Problem:**  
In MySQL 8.0, using `truncate` along with `force` in `destroy` operations may not function as expected due to stricter foreign key constraints.

**Affected Code:**
```ts
await RequestGroup.destroy({
    truncate: true,
    force: true,
});
```

**Solution:**  
Remove `truncate` and use `destroy` without `force`, or alternatively, drop the table if necessary. If foreign key constraints exist, consider disabling them temporarily.

**Updated Code:**
```ts
await RequestGroup.destroy({
    where: {},
});
```

### 2. Implicit Conversion Issues
**Problem:**  
MySQL 8.0 is less permissive with implicit conversions, especially when comparing different data types.

**Affected Code:**
```ts
where: {
    supplier_office_no: {
        [Op.ne]: null
    }
}
```

**Solution:**  
Ensure that the data types are consistent. Use `Op.is` to explicitly check for NULL values.

**Updated Code:**
```ts
where: {
    supplier_office_no: {
        [Op.not]: null
    }
}
```

### 3. Changes in `moment` Library Usage
**Problem:**  
The moment library may not be compatible with the latest version of Sequelize or MySQL. The date formatting might need adjustments.

**Affected Code:**
```ts
last_user_add_datetime: moment().toDate(),
```

**Solution:**  
Use native JavaScript Date or ensure that the moment library is properly configured.

**Updated Code:**
```ts
last_user_add_datetime: new Date(),
```

### 4. Reserved Keywords
**Problem:**  
MySQL 8.0 introduced new reserved keywords (e.g., `group`, `user`). If any of these keywords are used as column names or table names, it may cause issues.

**Affected Code:**
```ts
await RequestGroupUser.create(val1);
```
If `user` or `group` are part of the table/column names.

**Solution:**  
Wrap column/table names in backticks or rename them to avoid conflicts.

**Updated Code:**
```ts
await RequestGroupUser.create({
    'request_group_no': fgNo,
    'supplier_no': item1.supplier_no,
    'user_no': item2.user_no,
    'supplier_user_no': undefined,
});
```

### 5. Use of Associations with Sequelize
**Problem:**  
Changes in how Sequelize handles associations may lead to issues with `include` statements, particularly if associations are not defined accurately.

**Affected Code:**
```ts
const autoTumixSupUsers = await Supplier.findAll({
    include: ins1,
});
```

**Solution:**  
Double-check the associations and ensure they align with the latest Sequelize documentation. Update the `include` syntax if necessary.

**Updated Code:**
```ts
const autoTumixSupUsers = await Supplier.findAll({
    include: [{
        model: Office,
        as: 'supplierOffice',
        include: [{
            model: User,
            as: 'officeUsers',
            where: {
                authority: 1,
            }
        }]
    }]
});
```

## Conclusion
The transition from MySQL 5.7 to 8.0 introduces several changes that can affect existing SQL queries in applications. By addressing the issues identified in this report, you can ensure that the TypeScript code operates smoothly with the updated database version. Make sure to test each change thoroughly in a development environment before deploying to production.