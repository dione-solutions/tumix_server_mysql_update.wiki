# SQL Migration Report: Updating Queries for MySQL 8.0 Compatibility

## Overview
After migrating the SQL database from version 5.7 to 8.0, several queries in the TypeScript code are failing. This report identifies the problematic SQL queries, describes the issues, and provides solutions to update them for compatibility with MySQL 8.0.

### 1. Use of `ELT` and `FIELD` Functions
**Issue**: 
The use of `ELT` with `FIELD` may have unexpected behavior in MySQL 8.0 due to stricter type handling. When the `improvement_standards_no` array is empty, it can lead to errors.

**Example**:
```sql
UPDATE improvement_standards_2024revision
SET binding_time = ELT(FIELD(improvement_standards_no, :improvementStandardsNos), :bindingTime)
WHERE improvement_standards_no IN (:improvementStandardsNos);
```

**Solution**: 
Check if `:improvementStandardsNos` is not empty before executing the query. If it is empty, skip the update or provide a default value.

**Updated Query**:
```typescript
if (setRecords.length > 0) {
    const sql = `
    UPDATE improvement_standards_2024revision
    SET binding_time = ELT(FIELD(improvement_standards_no, :improvementStandardsNos), :bindingTime)
    WHERE improvement_standards_no IN (:improvementStandardsNos);
    `;
    // Execute query
}
```

### 2. Use of `FOR UPDATE`
**Issue**: 
Using `FOR UPDATE` in the `SELECT` statement may cause issues if not properly handled in transactions, especially with the new isolation levels in MySQL 8.0.

**Example**:
```sql
SELECT improvement_standards_no, driving_date, driver_no
FROM improvement_standards_2024revision
WHERE office_no = :officeNo
AND driver_no in (:driverNo)
AND driving_date >= :minDate
AND driving_date <= :maxDate
FOR UPDATE;
```

**Solution**: 
Ensure that the transaction is properly managed and that this query is executed in a transaction context.

**Updated Query**:
```typescript
await sequelize.transaction(async (t: Transaction) => {
    const results = await sequelize.query(sql, {
        replacements: {
            officeNo: officeNo,
            driverNo: driverNo,
            minDate: moment(minDate).format('YYYY/MM/DD'),
            maxDate: moment(maxDate).add(31, 'd').format('YYYY/MM/DD')
        },
        type: QueryTypes.SELECT,
        transaction: t
    });
});
```

### 3. `TIMESTAMPDIFF` with `LITERAL`
**Issue**: 
Using `sequelize.literal` within `TIMESTAMPDIFF` might not work as expected due to stricter syntax requirements in MySQL 8.0.

**Example**:
```sql
SELECT
    TIMESTAMPDIFF(MINUTE, rest_start_datetime, rest_end_datetime) AS rest_time
FROM drive_rec_rest;
```

**Solution**: 
Use `sequelize.fn` instead of `sequelize.literal` wherever applicable.

**Updated Query**:
```typescript
const splitRestData = await DriveRecRest.findAll({
    attributes: [
        'office_no',
        'driving_date',
        'driver_no',
        'rest_start_datetime',
        'rest_end_datetime',
        [sequelize.fn('TIMESTAMPDIFF', sequelize.fn('MINUTE'), sequelize.col('rest_start_datetime'), sequelize.col('rest_end_datetime')), 'rest_time']
    ],
    // other conditions
});
```

### 4. Handling of Date Formats
**Issue**: 
MySQL 8.0 has stricter date handling. The format used in date comparisons might lead to errors.

**Example**:
```sql
WHERE cal_date >= :minDate
AND cal_date <= :maxDate
```

**Solution**: 
Ensure that date formats are consistent and properly formatted before passing them to the query.

**Updated Query**:
```typescript
const formattedMinDate = moment(minDate).format('YYYY-MM-DD');
const formattedMaxDate = moment(maxDate).format('YYYY-MM-DD');

const results = await sequelize.query(sql, {
    replacements: {
        minDate: formattedMinDate,
        maxDate: formattedMaxDate,
        // other replacements
    },
    // other options
});
```

### Conclusion
The migration from MySQL 5.7 to 8.0 introduced stricter rules and behaviors that require updates to existing queries. The identified issues and proposed solutions should help in making the SQL queries compatible with MySQL 8.0. It is crucial to test each query after modification to ensure that they work as expected in the new environment.