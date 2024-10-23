# SQL Queries Update Report for MySQL 8.0 Compatibility

This report addresses the issues arising from the transition of the SQL database from version 5.7 to 8.0 in the TypeScript code provided. The main focus is on identifying failing SQL queries and updating them to work with the new database version.

## Overview of Changes in MySQL 8.0

MySQL 8.0 introduced several changes and improvements over version 5.7. Some of the key changes that may affect the provided code include:

1. **Removal of `group_concat` separator**: The `group_concat` function has changed its behavior in terms of default separator handling.
2. **Use of named parameters**: The `$parameter` style for binding variables has been deprecated in favor of `?` placeholders.
3. **Handling of NULL values**: The treatment of NULL values in sorting and grouping has been adjusted. 

## Identified Issues and Fixes

### 1. `select` Method

#### Original SQL Query
```sql
select 
    asm.allowance_set_no,
    asm.allowance_set_name,
    asm.commission_base,
    asm.tariff_info_no,
    ti.tariff_name,
    group_concat(am.allowance_no) allowance_numbers,
    group_concat(am.allowance_name separator '、') allowance_names 
from 
    allowance_set_master asm
    join allowance_relation_master arm on arm.allowance_set_no = asm.allowance_set_no
    join allowance_master am on am.allowance_no = arm.allowance_no
    left join tariff_info_master ti on ti.tariff_info_no = asm.tariff_info_no
where 
    asm.deletedAt is null
    and asm.office_no = $office_no
    and am.deletedAt is null
    and am.office_no = $office_no
    and arm.deletedAt is null
group by 
    asm.allowance_set_no,
    asm.allowance_set_name
```

#### Issues
- The use of `$office_no` as a placeholder is deprecated. 

#### Mocked Example of Updated Query
```ts
const sql = `
select 
    asm.allowance_set_no,
    asm.allowance_set_name,
    asm.commission_base,
    asm.tariff_info_no,
    ti.tariff_name,
    group_concat(am.allowance_no) as allowance_numbers,
    group_concat(am.allowance_name separator '、') as allowance_names 
from 
    allowance_set_master asm
    join allowance_relation_master arm on arm.allowance_set_no = asm.allowance_set_no
    join allowance_master am on am.allowance_no = arm.allowance_no
    left join tariff_info_master ti on ti.tariff_info_no = asm.tariff_info_no
where 
    asm.deletedAt is null
    and asm.office_no = ?
    and am.deletedAt is null
    and am.office_no = ?
    and arm.deletedAt is null
group by 
    asm.allowance_set_no,
    asm.allowance_set_name
`;

sequelize.query(sql, {
    type: QueryTypes.SELECT,
    replacements: [officeNo, officeNo]
});
```

#### Explanation
- The `$office_no` variable is replaced with `?`, and the `replacements` array is used to bind the variable values.

### 2. `selectAllowanceEditData` Method

#### Original SQL Query
```sql
select 
    am.allowance_no,
    am.allowance_name,
    am.allowance_position,
    am.allowance_info,
    0 as check_flag,
    am.sort_no
from 
    allowance_master am
where 
    am.deletedAt is null
    and am.office_no = $office_no
order by 
    am.sort_no is null desc, am.sort_no, am.allowance_name
```

#### Issues
- Similar to the first method, the use of `$office_no` is deprecated.

#### Mocked Example of Updated Query
```ts
const sql = `
select 
    am.allowance_no,
    am.allowance_name,
    am.allowance_position,
    am.allowance_info,
    0 as check_flag,
    am.sort_no
from 
    allowance_master am
where 
    am.deletedAt is null
    and am.office_no = ?
order by 
    am.sort_no is null desc, am.sort_no, am.allowance_name
`;

sequelize.query(sql, {
    type: QueryTypes.SELECT,
    replacements: [officeNo]
});
```

### Summary of Changes
- Replace all occurrences of `$parameter` style with `?` and use `replacements` for binding values.
- Ensure that any SQL functions or clauses that may have changed behavior in MySQL 8.0 are tested and validated.

## Conclusion

The provided TypeScript code needs adjustments to comply with the new SQL standards introduced in MySQL 8.0. The changes primarily involve the replacement of deprecated parameter binding styles and ensuring that SQL functions behave as expected. Testing should be conducted after making these changes to ensure that queries execute successfully in the new environment.