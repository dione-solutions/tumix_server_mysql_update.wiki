# SQL Query Update Report for TypeScript Code Migration from MySQL 5.7 to 8.0

## Overview

With the upgrade from MySQL version 5.7 to 8.0, certain SQL features and behaviors have changed, which may cause existing queries to fail. The following report outlines the identified issues in the SQL queries present in the TypeScript code located at `tumix_server/src/utils/portal/notice.util.ts`, along with suggested fixes.

### 1. Use of `LIMIT` with Variables

#### Problem
In MySQL 8.0, the use of `LIMIT` with variables directly in the query may lead to unexpected behavior if the variable is not properly sanitized or escaped. This could potentially open up the application to SQL injection attacks.

#### Affected Query
```sql
let limit_cond = "";
if (limit){
    limit_cond = ` LIMIT ${limit}`;
}
```

#### Suggested Fix
Use parameterized queries to ensure that the limit is safely handled. Change the query to include a placeholder for the limit:

```ts
let sql = `
    SELECT
    *
    FROM notice AS NOTICE_TABLE
    WHERE
        NOTICE_TABLE.deletedAt is null
        AND (
            NOTICE_TABLE.open_datetime < now() and NOTICE_TABLE.close_datetime > now()
        )
        ${open_area_general_cond}
        ${year_cond}
    ORDER BY
        NOTICE_TABLE.open_datetime DESC,
        NOTICE_TABLE.createdAt DESC
    LIMIT :limit
`;

sequelize.query(sql, {
    type: QueryTypes.SELECT,
    transaction: tran,
    replacements: { limit }
});
```

### 2. Use of Boolean Values in SQL Queries

#### Problem
In MySQL 8.0, using boolean values directly in SQL statements can lead to unexpected results. The representation of boolean values has changed, and it is generally recommended to use `1` for `true` and `0` for `false`.

#### Affected Query
```sql
let open_area_general_cond = "";
if (open_area_general){
    open_area_general_cond = `AND (NOTICE_TABLE.open_area_general = ${open_area_general})`;
}
```

#### Suggested Fix
Convert the boolean value to an integer before inserting it into the SQL query:

```ts
let open_area_general_cond = "";
if (open_area_general !== null) {
    open_area_general_cond = `AND (NOTICE_TABLE.open_area_general = ${open_area_general ? 1 : 0})`;
}
```

### 3. Handling of Date and Time Functions

#### Problem
MySQL 8.0 has introduced stricter handling of date and time functions. The `DATE_FORMAT` function remains valid, but there may be changes to how date comparisons are done, particularly with timezone considerations.

#### Affected Query
In the `getNoticeYear` method, the following SQL is used:

```sql
SELECT 
    DATE_FORMAT(open_datetime, '%Y') AS year, COUNT(open_datetime) AS count
FROM notice
WHERE 
    open_datetime <= NOW()
    AND deletedAt is null
    AND open_area_general = true
GROUP BY DATE_FORMAT(open_datetime, '%Y');
```

#### Suggested Fix
Ensure that the `NOW()` function is used consistently with the timezone of the database. Optionally, consider using `CURRENT_TIMESTAMP` for clarity:

```sql
SELECT 
    DATE_FORMAT(open_datetime, '%Y') AS year, COUNT(open_datetime) AS count
FROM notice
WHERE 
    open_datetime <= CURRENT_TIMESTAMP()
    AND deletedAt is null
    AND open_area_general = true
GROUP BY DATE_FORMAT(open_datetime, '%Y');
```

### Conclusion

The identified issues in the SQL queries are mostly related to the handling of boolean values, the safe use of variables in SQL statements, and the handling of date and time functions. By implementing the suggested fixes, the queries should work seamlessly with MySQL 8.0. Always ensure to test the updated queries thoroughly in a development environment before deploying to production.