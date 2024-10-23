# SQL Query Update Report for MySQL 8.0 Compatibility

## Overview
After updating the SQL database from version 5.7 to 8.0, certain SQL queries may no longer perform as expected due to changes in SQL syntax, reserved keywords, or default behaviors in the newer version. The following report identifies potential issues within the provided TypeScript code and recommends updates to ensure compatibility with MySQL 8.0.

## Identified Issues

### 1. Use of `IN` with Variables
**Problem:** The current implementation uses the `IN` clause directly with the `DISPLAY_SERVICE_SETTING` constants. If these constants are not properly sanitized or formatted as strings, this may lead to SQL injection vulnerabilities or syntax errors.

**Mocked Example:**
```sql
WHERE display_service_setting IN (1, 0)  -- Assuming DISPLAY_SERVICE_SETTING has these values
```

**Recommended Update:**
Instead of directly interpolating the values into the SQL string, use Sequelize's parameter binding to ensure proper handling of variable types and to prevent SQL injection:

```ts
let sql = `
    SELECT *
    FROM service_option_master
    WHERE display_service_setting IN (:displaySetting)
        AND deletedAt IS NULL
    ORDER BY service_option_no
`;
const displaySetting = [DISPLAY_SERVICE_SETTING.DISPLAY, DISPLAY_SERVICE_SETTING.NO_DISPLAY];

sequelize.query<ServiceOptionMaster>(sql, {
    replacements: { displaySetting },
    type: QueryTypes.SELECT,
}).then(result => {
    resolve(result);
}).catch(err => {
    console.trace('ApplicationErrorStackTrace');
    console.dir(err);
    reject(err);
});
```

### 2. Handling of NULL Values
**Problem:** While not directly causing failures, MySQL 8.0 has stricter handling of NULL values in certain contexts. The existing query checks for NULL on `deletedAt`, which should still work, but it's good practice to ensure that any changes in the database schema do not affect this logic.

**Recommended Update:**
Ensure that the database schema is updated to reflect the expected behavior of `deletedAt`. If using nullable types, verify that the application logic accounts for this.

### 3. Reserved Keywords
**Problem:** MySQL 8.0 introduced new reserved keywords. While the provided query does not currently use any reserved keywords, it's important to check that none of the column names or table names conflict with keywords in MySQL 8.0.

**Recommended Update:**
If any identifiers conflict with reserved keywords, enclose them in backticks. For example:
```sql
SELECT *
FROM `service_option_master`
WHERE `display_service_setting` IN (:displaySetting)
    AND `deletedAt` IS NULL
ORDER BY `service_option_no`
```

## Conclusion
The provided SQL queries are mostly compatible with MySQL 8.0. However, to enhance security and ensure proper execution, it is strongly recommended to implement parameter binding for variables and verify that no schema changes or reserved keyword conflicts are affecting the queries. By following the recommendations outlined above, the application should function correctly with the updated MySQL version.