# Report on SQL Query Failures after Database Upgrade from MySQL 5.7 to 8.0

## Overview
The code provided is designed to handle the one-time password (OTP) authentication process. However, after upgrading from MySQL version 5.7 to version 8.0, certain SQL queries may fail due to changes in SQL syntax, reserved keywords, or default behaviors in the new version. Below, we will identify the segments of the code that are likely to be affected by the upgrade, describe the problem, and provide solutions.

## Identified Issues

### 1. Use of `JSON` Data Type
MySQL 8.0 has improved support for JSON data types, but certain functions and their handling may have changed. If any queries involve JSON data, they should be reviewed for compatibility.

**Example Problematic Code:**
```ts
parseData = JSON.parse(req.body.requestJson);
```

**Fix:**
Ensure that the JSON data being parsed is correctly formatted. If there are any new JSON functions or operators available in MySQL 8.0, consider utilizing them for better performance.

### 2. Reserved Keywords
In MySQL 8.0, certain keywords may have become reserved. For instance, if any column names or table names in the SQL queries are reserved keywords, they could lead to syntax errors.

**Example Problematic Code:**
```ts
const userInfo = await User.findOne({ where: { user_no: req.user.user_no } });
```

**Fix:**
Enclose the column names or table names in backticks to avoid conflicts with reserved keywords.

**Updated Code:**
```ts
const userInfo = await User.findOne({ where: { `user_no`: req.user.user_no } });
```

### 3. Changes in Default SQL Modes
MySQL 8.0 has stricter SQL modes by default. This can lead to errors in data insertion or updates if the data does not conform to the expected formats.

**Example Problematic Code:**
```ts
const sendTel = userInfo["tel_for_sms"].replace(/-/g,"");
```

**Fix:**
Ensure that the data being processed adheres to the expected formats. Validate the data before executing any SQL queries.

### 4. Handling of NULL Values
MySQL 8.0 has changes in how NULL values are treated in comparisons. If any SQL queries involve NULL checks, they must be explicitly handled.

**Example Problematic Code:**
```ts
if (!userInfo || !userInfo?.["tel_for_sms"]) {
```

**Fix:**
Explicitly check for NULL values using IS NULL.

**Updated Code:**
```ts
if (!userInfo || userInfo["tel_for_sms"] === null) {
```

### 5. Changes in Aggregation Functions
If there are any aggregation functions used in the queries, they may behave differently in MySQL 8.0.

**Example Problematic Code:**
```ts
const sendCounter = await TcOneTimePasswordUtil.incrRedisCache(CACHE_TYPE.OTP_SEND_COUNTER, CacheUtil.OTP_RETRY_COUNTER_EXPIRES, req.user);
```

**Fix:**
Review the implementation of `incrRedisCache` to ensure compatibility with aggregation changes in MySQL 8.0. If it relies on aggregate functions, ensure they are correctly used.

## Conclusion
The upgrade from MySQL 5.7 to 8.0 may introduce several breaking changes in SQL queries. The segments identified above should be reviewed and updated to ensure compatibility with the new database version. By addressing reserved keywords, NULL handling, and ensuring correct data formats, the code should function as expected in MySQL 8.0.

## Mocked Example of Updated Code
Here’s a mocked example illustrating the changes:

```ts
// Original Code
const userInfo = await User.findOne({ where: { user_no: req.user.user_no } });

// Updated Code
const userInfo = await User.findOne({ where: { `user_no`: req.user.user_no } });
if (!userInfo || userInfo["tel_for_sms"] === null) {
    // Handle the case where the phone number is not available
}
```

By making these adjustments, the code should operate correctly in the new MySQL 8.0 environment.