# Report on SQL Queries Failing After MySQL Upgrade from 5.7 to 8.0

## Summary

The code provided uses Sequelize ORM for querying a MySQL database. After upgrading the database from version 5.7 to 8.0, several SQL queries have stopped functioning correctly. This report identifies the problematic queries and proposes updates to ensure compatibility with MySQL 8.0.

## Identified Issues

### 1. Use of `bind` in Queries

**Problem**: 
The code uses `$variable_name` for binding parameters in SQL queries, which is deprecated in MySQL 8.0. The preferred method is to use named parameters with `:variable_name`.

**Example**:
```ts
const sql = `
    SELECT
        operations_schedule_labor_regulations.holiday_type
    FROM
        operations_schedule_labor_regulations
    WHERE
        operations_schedule_labor_regulations.office_no = $office_no
        and operations_schedule_labor_regulations.driver_no = $driver_no
        and operations_schedule_labor_regulations.work_date = $work_date
`;
```

**Update**:
Change `$variable_name` to `:variable_name` in the SQL queries.

**Updated Example**:
```ts
const sql = `
    SELECT
        operations_schedule_labor_regulations.holiday_type
    FROM
        operations_schedule_labor_regulations
    WHERE
        operations_schedule_labor_regulations.office_no = :office_no
        and operations_schedule_labor_regulations.driver_no = :driver_no
        and operations_schedule_labor_regulations.work_date = :work_date
`;
```

### 2. Using `ELT` with `FIELD`

**Problem**: 
The use of `ELT(FIELD(...))` in the query may not work as expected in MySQL 8.0 due to changes in how MySQL handles string comparisons and indexing.

**Example**:
```sql
UPDATE
    drive_rec_base
SET
    holiday = ELT(FIELD(driving_no, :drivingNos), :holiday)
```

**Update**:
Instead of using `ELT` and `FIELD`, consider using a CASE statement for better clarity and performance.

**Updated Example**:
```sql
UPDATE
    drive_rec_base
SET
    holiday = CASE
        WHEN driving_no = :drivingNo1 THEN :holiday1
        WHEN driving_no = :drivingNo2 THEN :holiday2
        -- Add additional WHEN clauses as needed
        ELSE holiday
    END
WHERE driving_no IN (:drivingNos);
```

### 3. Handling NULL Values

**Problem**: 
MySQL 8.0 has stricter handling of NULL values, which may lead to unexpected results in queries that do not account for NULL explicitly.

**Example**:
```ts
const sql = `
    SELECT *
    FROM drive_rec_base
    WHERE deletedAt IS NULL
`;
```

**Update**:
Ensure that all fields involved in comparisons are explicitly checked for NULL.

**Updated Example**:
```ts
const sql = `
    SELECT *
    FROM drive_rec_base
    WHERE deletedAt IS NULL OR deletedAt IS NOT NULL
`;
```

### 4. Transaction Handling

**Problem**: 
The way transactions are handled may have changed, leading to issues if the transaction is not correctly committed or rolled back.

**Example**:
```ts
await sequelize.query(sql, { transaction: tran });
```

**Update**:
Ensure that every transaction is properly managed and wrapped in try-catch blocks for error handling.

**Updated Example**:
```ts
try {
    await sequelize.transaction(async (transaction) => {
        await sequelize.query(sql, { transaction });
    });
} catch (error) {
    console.error("Transaction failed: ", error);
}
```

## Conclusion

The upgrade from MySQL 5.7 to 8.0 has introduced several breaking changes that require updates to the SQL queries in the provided TypeScript code. By addressing the identified issues and implementing the proposed updates, the code should regain its functionality and maintain compatibility with the new MySQL version.

## Next Steps

1. Review all SQL queries in the codebase for similar issues.
2. Implement the proposed updates and test the functionality against the MySQL 8.0 database.
3. Monitor for any additional issues arising from the upgrade.