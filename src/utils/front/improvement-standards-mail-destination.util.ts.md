# Report on SQL Queries Failing After Database Upgrade from MySQL 5.7 to 8.0

## Overview

The transition from MySQL version 5.7 to 8.0 introduced several changes that can affect existing SQL queries. This report identifies the specific segments of TypeScript code that are likely failing due to incompatibility with the new database version and provides recommendations on how to fix them.

## Identified Issues

### 1. Use of `NOW()` Function in Queries

#### Problem:
In the `getMailUserFromMailUserSession` method, the `sequelize.fn("NOW")` function is used to retrieve the current timestamp. In MySQL 8.0, the behavior of certain SQL functions may be affected by changes in SQL mode settings.

#### Current Code:
```ts
mail_cersification_session_limit: {
    [Op.gt]: sequelize.fn("NOW"),
},
```

#### Suggested Update:
Instead of using `sequelize.fn("NOW")`, you can replace it with `sequelize.literal("CURRENT_TIMESTAMP")`, which is a more explicit way to get the current time.

#### Updated Code:
```ts
mail_cersification_session_limit: {
    [Op.gt]: sequelize.literal("CURRENT_TIMESTAMP"),
},
```

### 2. Changes in the Default SQL Mode

#### Problem:
MySQL 8.0 has stricter default SQL modes, including `STRICT_TRANS_TABLES` and `ONLY_FULL_GROUP_BY`. These modes can lead to errors if queries do not adhere to these standards.

#### Current Code:
```ts
ImprovementStandardsMailDestination.findAll({
    where: {
        mail_user_mail_address: mailAddress,
        office_no: officeNo,
    },
    paranoid: true,
})
```

If any of these fields are involved in aggregation or groupings without proper handling, it could cause failures.

#### Suggested Update:
Ensure that all queries that involve conditions on columns that might have null values are handled properly. Consider adding `null` handling or ensuring that the query logic aligns with the stricter SQL mode.

### 3. Use of `paranoid` Option

#### Problem:
The `paranoid` option is used in queries to filter out soft-deleted records. In MySQL 8.0, ensure that your models are correctly configured to support soft deletes.

#### Current Code:
```ts
paranoid: true,
```

#### Suggested Update:
Verify that the models for `ImprovementStandardsMailDestination` and `User` are configured correctly to support soft deletes. If the underlying table structure does not accommodate soft deletes, this could lead to issues.

### 4. Error Handling

#### Problem:
Error handling in Sequelize may not provide sufficient detail for debugging. The current use of `console.trace` and `console.dir` may not capture the root cause of SQL errors effectively.

#### Current Code:
```ts
.catch((err) => {
    console.trace("ApplicationErrorStackTrace");
    console.dir(err);
    return reject(err);
});
```

#### Suggested Update:
Enhance error logging to include more context about the SQL query that failed. Consider including the SQL message and stack trace.

#### Updated Code:
```ts
.catch((err) => {
    console.error("SQL Error:", err.message);
    console.error("SQL Query:", err.sql); // Assuming err.sql is available
    return reject(err);
});
```

## Conclusion

The transition to MySQL 8.0 requires careful consideration of SQL function usage, query structure, and error handling. The identified issues should be addressed to ensure compatibility with the new version. The suggested updates will help mitigate potential errors and improve the robustness of the application.