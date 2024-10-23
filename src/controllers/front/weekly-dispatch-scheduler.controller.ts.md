# SQL Query Update Report for Migration from MySQL 5.7 to 8.0

## Overview
This report identifies SQL queries in the provided TypeScript code that may fail due to changes in MySQL from version 5.7 to 8.0. It provides explanations of the issues, includes mocked examples, and suggests updates to ensure compatibility with MySQL 8.0.

## Identified Issues

### 1. **Use of `paranoid` option in Sequelize**
**Problem:**
In Sequelize, the `paranoid` option allows for soft deletes. However, in MySQL 8.0, using soft deletes might lead to unexpected behavior if the underlying structure of the database changes. 

**Example:**
```ts
const findData = await DailyDrivingData.findAll({
  attributes: [
    [sequelize.literal('true'), 'check']
  ],
  where: {
    office_no: session.office_no,
    timeline_no: param?.timelineNo,
    working_time_no: param?.workingTimeNo
  },
  paranoid: true, // This may cause issues with soft deletes in MySQL 8.0
  raw: true,
  transaction: tran
});
```

**Update:**
Remove the `paranoid` option if not required, or ensure that the underlying table structure supports soft deletes.

```ts
const findData = await DailyDrivingData.findAll({
  attributes: [
    [sequelize.literal('true'), 'check']
  ],
  where: {
    office_no: session.office_no,
    timeline_no: param?.timelineNo,
    working_time_no: param?.workingTimeNo
  },
  raw: true,
  transaction: tran
});
```

### 2. **Handling of NULL values in WHERE clauses**
**Problem:**
MySQL 8.0 has stricter handling of NULL values in comparisons, which could lead to queries returning no results when they previously did.

**Example:**
```ts
if ( target_working_time_no != 0 ) {
  const calculate_chip = await WeeklyDispatchSchedulerUtil.selectWorkingTimeChips( target_working_time_no, tdata.timeline_no, tran );
}
```

**Update:**
Ensure that conditions appropriately handle NULL values. Use `IS NULL` or `IS NOT NULL` as needed.

```ts
if (target_working_time_no !== null && target_working_time_no !== undefined) {
  const calculate_chip = await WeeklyDispatchSchedulerUtil.selectWorkingTimeChips(target_working_time_no, tdata.timeline_no, tran);
}
```

### 3. **Use of `sequelize.literal` in raw queries**
**Problem:**
Using `sequelize.literal` in raw queries can lead to SQL injection vulnerabilities and may behave differently under MySQL 8.0.

**Example:**
```ts
const findData = await DailyDrivingData.findAll({
  attributes: [
    [sequelize.literal('true'), 'check']
  ],
  //...
});
```

**Update:**
Use Sequelize's built-in methods to construct queries safely. Replace `sequelize.literal` with appropriate Sequelize functions.

```ts
const findData = await DailyDrivingData.findAll({
  attributes: [
    [sequelize.fn('true'), 'check']
  ],
  //...
});
```

### 4. **Changes in default character set**
**Problem:**
MySQL 8.0 defaults to `utf8mb4` for string columns. If the application was not designed for this, it may lead to compatibility issues.

**Example:**
If string columns are defined as `varchar`, the application might break if it tries to insert characters not supported by the previous character set.

**Update:**
Ensure that all string columns are compatible with `utf8mb4`.

```sql
ALTER TABLE your_table_name MODIFY your_column_name VARCHAR(255) CHARACTER SET utf8mb4;
```

### 5. **Deprecation of certain SQL modes**
**Problem:**
MySQL 8.0 has deprecated certain SQL modes that were available in 5.7. This can cause queries that rely on these modes to fail.

**Example:**
```sql
SET sql_mode = 'STRICT_ALL_TABLES';
```

**Update:**
Review and adjust SQL modes as needed, and ensure that your application logic adheres to the new standards.

```sql
SET sql_mode = 'STRICT_TRANS_TABLES';
```

## Conclusion
This report highlights the potential issues that may arise when migrating from MySQL 5.7 to 8.0. Each identified issue includes an example and suggested updates to ensure compatibility with the new database version. It is crucial to conduct thorough testing following these updates to confirm that the application behaves as expected.