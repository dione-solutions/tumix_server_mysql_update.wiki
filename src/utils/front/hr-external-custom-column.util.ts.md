# Report on SQL Query Failures after MySQL Upgrade from 5.7 to 8.0

## Overview
After upgrading the MySQL database from version 5.7 to 8.0, several SQL queries in the TypeScript code are failing. This report identifies the problematic segments and provides solutions to update them to work with the new version.

### 1. **Named Parameters Syntax**
**Issue:**
In MySQL 8.0, the use of named parameters (like `$office_no`) in raw queries can lead to unexpected behavior. Named parameters are not natively supported in the same way as in some other SQL dialects.

**Affected Queries:**
- `selectByOffice`
- `select`
- `selectExternalCustomColumnCalculation`

**Example of Failure:**
```sql
where
    ecc.office_no = $office_no
```

**Solution:**
Change named parameters to positional parameters (using `?` as placeholders) and pass the values in an array.

**Updated Code:**
```ts
public static selectByOffice(officeNo: number): Promise<any> {
    const sql = `
    select
        external_custom_column_no,
        external_custom_column_name,
        external_custom_column_category,
        calculation_disp
    from
        external_custom_column ecc
    where
        ecc.office_no = ?
        and ecc.deletedAt is null
    `;
    return sequelize.query(sql, {
        type: QueryTypes.SELECT,
        replacements: [officeNo] // Pass the officeNo as a replacement
    });
}
```

### 2. **TIME_FORMAT Function**
**Issue:**
The `TIME_FORMAT` function is still available in MySQL 8.0; however, if the output format is not compatible or if there are implicit conversions, it may lead to issues.

**Affected Query:**
- `select`

**Example of Failure:**
```sql
, TIME_FORMAT(calculation_time, '%H') as calculation_time_h
```

**Solution:**
Ensure that `calculation_time` is of a TIME data type and check for implicit conversions. If the column type has changed, consider using alternative functions or casting.

**Updated Code:**
```ts
public static select(externalCustomColumnNo: number = 0): Promise<any> {
    const sql = `
    select
        external_custom_column_no,
        external_custom_column_name,
        external_custom_column_category,
        calculation_number_operator,
        cast(calculation_number as decimal(8,3)) as calculation_number,
        calculation_time_operator,
        EXTRACT(HOUR FROM calculation_time) as calculation_time_h, -- Updated to EXTRACT
        EXTRACT(MINUTE FROM calculation_time) as calculation_time_m
    from
        external_custom_column ecc
    where
        ecc.external_custom_column_no = ?
        and ecc.deletedAt is null
    `;
    return sequelize.query(sql, {
        type: QueryTypes.SELECT,
        replacements: [externalCustomColumnNo]
    });
}
```

### 3. **Potential Changes in `destroy` Method Behavior**
**Issue:**
The behavior of the `destroy` method may have changed, especially around soft deletes and the handling of transactions.

**Affected Queries:**
- `delete`
- `deleteCalculation`

**Example of Failure:**
```ts
return ExternalCustomColumn.destroy({
    where: {
        external_custom_column_no: externalCcustomColumnNo,
    },
    transaction: t
});
```

**Solution:**
Make sure that the `deletedAt` field is correctly indexed and that the transaction handling is compliant with the new version. If necessary, check to see if `force` should be explicitly used.

**Updated Code:**
```ts
public static delete(externalCcustomColumnNo: number, t: Transaction): Promise<any> {
    return ExternalCustomColumn.destroy({
        where: {
            external_custom_column_no: externalCcustomColumnNo,
        },
        transaction: t,
        // Consider adding a condition to handle soft deletes if required
    });
}
```

### Conclusion
The SQL queries in the provided TypeScript code need adjustments to work with MySQL 8.0, primarily concerning the use of named parameters, potential issues with the `TIME_FORMAT` function, and ensuring proper transaction handling in the `destroy` methods. By implementing the suggested updates, the code should function correctly with the new database version.