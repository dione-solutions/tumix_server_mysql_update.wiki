# SQL Migration Report for NegotiationBadgeController

## Overview
The migration from MySQL version 5.7 to 8.0 may introduce compatibility issues due to changes in SQL syntax, default settings, and reserved keywords. This report identifies potential SQL queries within the `NegotiationBadgeController` that may be failing and provides guidance on how to update them for compatibility with MySQL 8.0.

## Identified Issues

### 1. Reserved Keywords
MySQL 8.0 has introduced new reserved keywords. If any of the identifiers (e.g., table names, column names) in the SQL queries match these reserved keywords, it may lead to failures.

#### Example
If `result` is a column name and is now a reserved keyword in MySQL 8.0, it should be wrapped in backticks.

```sql
SELECT `result` FROM `table_name` WHERE ...
```

### 2. SQL Mode Changes
MySQL 8.0 has stricter SQL modes by default. It enforces stricter error handling for invalid dates, empty values, and other constraints that may not have been enforced in 5.7.

#### Example
If a query uses an implicit conversion, ensure that explicit conversion is used:

```sql
-- Old way (may fail in 8.0 due to strict mode)
SELECT * FROM `table_name` WHERE `date_column` = 'invalid_date'

-- Updated way
SELECT * FROM `table_name` WHERE `date_column` = STR_TO_DATE('valid_date', '%Y-%m-%d')
```

### 3. Changes in Aggregate Functions
The behavior of aggregate functions and window functions has been enhanced in MySQL 8.0. Review any queries that utilize these functions to ensure they are compliant.

#### Example
If the code uses a window function without proper partitioning, it should be reviewed.

```sql
-- Old way
SELECT SUM(`amount`) OVER() FROM `table_name`

-- Updated way (with partitioning)
SELECT SUM(`amount`) OVER(PARTITION BY `group_column`) FROM `table_name`
```

## Mocked Query Updates

### 1. Updating Reserved Keywords
If the query in `NegotiationBadgeUtil.cargoBadgeCount` uses `result`, it should be updated as follows:

```ts
// Old Query Example
const result = await sequelize.query("SELECT result FROM cargo WHERE ...");

// Updated Query Example
const result = await sequelize.query("SELECT `result` FROM cargo WHERE ...");
```

### 2. Handling SQL Modes
Ensure any queries that may have implicit conversions are updated to use explicit conversions:

```ts
// Old Query Example
const result = await sequelize.query("SELECT * FROM table WHERE date_column = 'invalid_date'");

// Updated Query Example
const result = await sequelize.query("SELECT * FROM table WHERE date_column = STR_TO_DATE('valid_date', '%Y-%m-%d')");
```

### 3. Review Aggregate Functions
If the queries in `NegotiationBadgeUtil` use aggregate functions, ensure they are correctly partitioned:

```ts
// Old Query Example
const result = await sequelize.query("SELECT SUM(amount) OVER() FROM table_name");

// Updated Query Example
const result = await sequelize.query("SELECT SUM(amount) OVER(PARTITION BY group_column) FROM table_name");
```

## Conclusion
When migrating from MySQL 5.7 to 8.0, it is crucial to review all SQL queries for compatibility issues related to reserved keywords, stricter SQL modes, and changes in aggregate function behavior. The examples provided in this report should serve as a guideline for updating the code in `NegotiationBadgeController` and ensuring proper functionality in the new database version.