# SQL Update Report for TypeScript Code

This report outlines the SQL queries in the TypeScript code that are likely to fail due to the update from MySQL version 5.7 to 8.0. Each section will describe the problem, provide a mocked example, and suggest how to update the query to be compatible with the new database version.

## 1. Problem with Bind Parameters

### Issue Description
In MySQL 8.0, the named parameter syntax using `$parameter_name` is not supported. Instead, you should use `?` placeholders for bind parameters.

### Affected Query
#### `selectOfficeAttendanceOutput` Method
```ts
whereConditions.push(`and office_attendance_output_pattern_no = $pattern_no`);
```

### Suggested Update
Replace named parameters with `?` placeholders. The order of the parameters in the `bind` object should match the order of their appearance in the SQL query.

#### Updated Code
```ts
let whereConditions: string[] = [];
if (patternNo) {
    whereConditions.push(`and office_attendance_output_pattern_no = ?`);
}
if (officeAttendanceColumnMasterNo){
    whereConditions.push(`and office_attendance_column_master_no = ?`);
}
if (allowanceNo){
    whereConditions.push(`and allowance_no = ?`);
}
if (columnDivision){
    whereConditions.push(`and column_division = ?`);
}
const sql = `
    ... 
    where
        office_no = ?
    and output_type = ?
    and disp_flag = 1
    and deletedAt is null
        ${whereConditions.join(' ')}
    order by office_attendance_output_no, sort_no
`;
return sequelize.query(sql, {
    bind: [
        officeNo,
        outputType,
        allowanceNo,
        patternNo,
        officeAttendanceColumnMasterNo,
        columnDivision
    ],
    type: QueryTypes.SELECT
});
```

## 2. String Comparison and NULL Handling

### Issue Description
MySQL 8.0 has stricter rules regarding NULL comparisons. Ensure that you handle NULL values correctly, especially in conditions that rely on `IS NULL`.

### Affected Query
#### `deleteOfficeAttendanceOutput` Method
```ts
WHERE
    office_no = $officeNo
AND office_attendance_output_pattern_no = $patternNo
```

### Suggested Update
Ensure that you explicitly check for NULL values if necessary, but the SQL syntax itself should remain unchanged as it is already compliant.

#### Updated Code
No changes needed.

## 3. Transaction Handling

### Issue Description
If using transactions, ensure that they are properly managed as MySQL 8.0 may have different transaction isolation levels that could impact behavior.

### Affected Queries
#### All Methods using Transaction
```ts
return sequelize.query(sql, {
    transaction: tran
});
```

### Suggested Update
Ensure that the transaction is properly started and committed/rolled back as necessary. This is not a direct SQL change but a best practice consideration.

#### Updated Code
No changes needed in the SQL syntax, but ensure proper transaction management in the calling code.

## Summary of Changes
1. **Replace `$parameter_name` with `?` placeholders** in all SQL queries to comply with MySQL 8.0.
2. **Ensure NULL handling is correct**, particularly in comparisons.
3. **Maintain proper transaction management** in all relevant methods.

By making these updates, the TypeScript code should become compliant with MySQL 8.0 and function correctly.