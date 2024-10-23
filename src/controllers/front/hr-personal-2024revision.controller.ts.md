# SQL Migration Report for TypeScript Code

## Overview
The code provided is built using TypeScript and utilizes Sequelize ORM to interact with a SQL database. After upgrading the SQL database from version 5.7 to version 8.0, several SQL queries may encounter issues due to changes in SQL syntax, reserved words, and other breaking changes introduced in MySQL 8.0.

## Identified Issues and Solutions

### 1. **Use of `deletedAt` with `Op.is`**
**Problem**: In MySQL 8.0, the handling of NULL values has become stricter. The query that checks for `deletedAt` using `Op.is` might not behave as expected.

**Affected Code**:
```ts
const EmployeeGroupList = await ComplianceInfoType.findAll({
    where: {
        office_no: session.office_no,
        setting_key: "EMPLOYEE_GROUP",
        deletedAt: {
            [Op.is]: null
        }
    },
    ...
});
```

**Solution**: Use `Op.eq` with `null` instead of `Op.is`. This aligns with the updated handling of NULL values in MySQL 8.0.

**Updated Code**:
```ts
const EmployeeGroupList = await ComplianceInfoType.findAll({
    where: {
        office_no: session.office_no,
        setting_key: "EMPLOYEE_GROUP",
        deletedAt: {
            [Op.eq]: null
        }
    },
    ...
});
```

### 2. **Transaction Handling**
**Problem**: The transaction handling in Sequelize needs to ensure that the transaction object is correctly passed to all queries that require it. The current implementation might cause issues if the transaction is not properly utilized across all queries.

**Affected Code**:
```ts
return sequelize.transaction((tran: Transaction) => HrGridService.getData(rj, session, tran));
```

**Solution**: Ensure that all database queries within the transaction properly utilize the transaction object. Review all occurrences of transaction handling in the code.

**Updated Example**:
```ts
return sequelize.transaction(async (tran: Transaction) => {
    const result = await HrGridService.getData(rj, session, tran);
    return result;
});
```

### 3. **Reserved Words**
**Problem**: MySQL 8.0 has introduced new reserved words that may conflict with existing column names or table names. If any of the queries use reserved words (like `order`, `group`, etc.) as identifiers without backticks, they will fail.

**Example**:
If the `order` is being used as a column name, it needs to be enclosed in backticks.

**Affected Code**:
```ts
const EmployeeGroupList = await ComplianceInfoType.findAll({
    order: ['contents', 'sort_no'], // 'order' could be a reserved word
    ...
});
```

**Solution**: Enclose reserved words in backticks.

**Updated Code**:
```ts
const EmployeeGroupList = await ComplianceInfoType.findAll({
    order: [['contents', 'ASC'], ['sort_no', 'ASC']],
    ...
});
```

### 4. **Date Functions and Formats**
**Problem**: The date handling functions may need adjustment due to stricter date parsing and formatting rules in MySQL 8.0.

**Affected Code**:
```ts
where.drivingDateFrom = moment(drivingDateFrom).add(-1, 'month').add(Number(operationDeadline), 'days').toDate();
```

**Solution**: Ensure that the date formats are compatible with MySQL 8.0. You might also want to check if using `moment` is still appropriate or if native date functions should be used.

**Updated Example**:
```ts
where.drivingDateFrom = moment(drivingDateFrom).subtract(1, 'month').add(Number(operationDeadline), 'days').toDate();
```

### 5. **Handling of JSON Data**
**Problem**: If there are any queries that manipulate JSON data types, ensure they comply with the new JSON functions introduced in MySQL 8.0.

**Solution**: Review any queries using JSON and ensure they utilize the appropriate functions for MySQL 8.0.

## Conclusion
After upgrading to MySQL 8.0, the above changes are necessary to ensure that the TypeScript code functions correctly with the new database version. It is crucial to test all SQL queries thoroughly after making these updates to confirm that they perform as expected.