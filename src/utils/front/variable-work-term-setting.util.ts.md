# Report on SQL Queries Failing After MySQL Upgrade from 5.7 to 8.0

After upgrading the SQL database from version 5.7 to 8.0, several queries in the TypeScript code are failing due to changes in MySQL's handling of certain SQL features. Below, I will identify the specific queries that are likely failing and provide solutions for each.

## 1. Parameterized Queries with `bind`

### **Problem:**
In MySQL 8.0, the use of named parameters (e.g., `$officeNo`) in queries is no longer supported. Instead, you should use `:parameterName` syntax for named parameters.

### **Affected Queries:**
- `select` method
- `selectPeriod` method

### **Example of Failing Code:**
```ts
const sql = `
select
    variable_work_monthly_no,
    office_no,
    work_month,
    work_days,
    holidays,
    work_time,
    TIME_FORMAT( work_time, '%H' ) work_time_hour,
    TIME_FORMAT( work_time, '%i' ) work_time_minutes
from variable_work_monthly
where
    office_no = $officeNo
    and variable_work_base_no = $variableWorkBaseNo
    and deletedAt IS NULL
`;
```

### **Updated Code:**
```ts
const sql = `
select
    variable_work_monthly_no,
    office_no,
    work_month,
    work_days,
    holidays,
    work_time,
    TIME_FORMAT( work_time, '%H' ) work_time_hour,
    TIME_FORMAT( work_time, '%i' ) work_time_minutes
from variable_work_monthly
where
    office_no = :officeNo
    and variable_work_base_no = :variableWorkBaseNo
    and deletedAt IS NULL
`;
```

## 2. Using `ELT` and `FIELD` in Updates

### **Problem:**
The use of `ELT` and `FIELD` functions in the `bulkUpdateMonthly` method may not work as intended if the data types don't match or are not handled properly. MySQL 8.0 has tighter checks on data types.

### **Affected Query:**
- `bulkUpdateMonthly` method

### **Example of Failing Code:**
```ts
const sql = `
update
    variable_work_monthly
set
      work_days = ELT( FIELD( variable_work_monthly_no, :variableWorkNos ), :workDays )
    , holidays  = ELT( FIELD( variable_work_monthly_no, :variableWorkNos ), :holidays )
    , work_time = ELT( FIELD( variable_work_monthly_no, :variableWorkNos ), :workTime )
    , updated_user_no = :updatedUserNo
where
      variable_work_monthly_no IN( :variableWorkNos )
      and office_no = :officeNo
`;
```

### **Updated Code:**
Consider using a more straightforward approach without relying on `ELT` and `FIELD` for better clarity and to avoid potential data type issues.

```ts
const updates = updateList.map(u => {
    return `(
        CASE 
            WHEN variable_work_monthly_no = ${u.variable_work_monthly_no} THEN ${u.work_days}
        END
    )`
}).join(', ');

const sql = `
update
    variable_work_monthly
set
    work_days = CASE variable_work_monthly_no
        ${updates}
    END,
    updated_user_no = :updatedUserNo
where
    variable_work_monthly_no IN( :variableWorkNos )
    and office_no = :officeNo
`;
```

## 3. Handling of NULL Values

### **Problem:**
MySQL 8.0 has introduced stricter handling of NULL values in some contexts. If any of the fields being updated can be NULL, ensure that your application logic accounts for this.

### **Affected Queries:**
- `bulkInsertMonthly`
- `bulkInsertSpecificPeriod`

### **Example of Failing Code:**
```ts
VariableWorkMonthly.bulkCreate(createList, {
    transaction: t
});
```

### **Updated Code:**
Ensure that you are properly handling NULL values in your `createList` prior to the bulk insert.

```ts
createList = createList.map(item => ({
    ...item,
    work_days: item.work_days ?? 0, // Example handling for NULL
    holidays: item.holidays ?? 0, // Example handling for NULL
}));

VariableWorkMonthly.bulkCreate(createList, {
    transaction: t
});
```

## Conclusion

The upgrade to MySQL 8.0 has introduced several changes that necessitate updates to the SQL queries within the TypeScript code. By addressing the issues identified above, the application will be better aligned with the new database version, ensuring smoother operation and improved reliability.