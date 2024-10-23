# Report on SQL Query Failures after Database Update from MySQL 5.7 to 8.0

## Overview

After updating the SQL database from version 5.7 to version 8.0, certain SQL queries in the TypeScript code have failed due to deprecated features, changes in default behaviors, or stricter SQL mode settings. This report identifies the problematic queries, explains the issues, and provides examples and solutions for each case.

## Identified Issues

### 1. Strict SQL Mode and NULL Handling

**Problem:**
MySQL 8.0 introduced stricter SQL modes by default, including modes like `STRICT_TRANS_TABLES`, which can lead to errors if any query attempts to insert or update with `NULL` values when the column is defined as `NOT NULL`.

**Example:**
If any of the `createAppliRead` functions is trying to insert a record with a `NULL` value for a `NOT NULL` column, it will cause an error.

**Solution:**
Ensure that all required fields are populated before executing the insert query. You can either set default values or validate that the data is not `NULL`.

**Mock Example:**
```ts
if (readDatetime == null) {
    readDatetime = moment().format("YYYY-MM-DD HH:mm:ss"); // Set a default value
}
```

### 2. Changes in Date and Time Functions

**Problem:**
Certain date and time functions have been deprecated or changed in MySQL 8.0. For example, using `NOW()` or `CURRENT_TIMESTAMP` in a context that expects a specific timezone might lead to inconsistencies.

**Example:**
If the `createAppliRead` function uses `NOW()` without specifying the timezone, it may not behave as expected.

**Solution:**
Use `UTC_TIMESTAMP()` or explicitly set the timezone in queries where date and time are involved.

**Mock Example:**
```sql
INSERT INTO appli_read (driver_no, notification_type, driver_message_no, read_datetime)
VALUES (?, ?, ?, UTC_TIMESTAMP())
```

### 3. JSON Data Type Updates

**Problem:**
MySQL 8.0 has improved support for JSON data types, but also introduces stricter validation for JSON functions. If any queries attempt to manipulate JSON data without proper formatting, it will fail.

**Example:**
If the driver data or notification data is stored as JSON and not properly formatted, it can throw an error when using JSON functions.

**Solution:**
Validate JSON data before executing any queries that involve JSON functions. Use `JSON_VALID()` to check for valid JSON.

**Mock Example:**
```ts
if (!isValidJSON(rj)) {
    return resolve(new ApplicationError("Invalid JSON format").responseSend(res));
}

function isValidJSON(data: any) {
    try {
        JSON.stringify(data);
        return true;
    } catch (e) {
        return false;
    }
}
```

### 4. Table Collation and Character Set Issues

**Problem:**
MySQL 8.0 has changed default character sets and collations, which can lead to issues when performing string comparisons or joins.

**Example:**
If the query is comparing strings between two tables with different collations, it may yield unexpected results or errors.

**Solution:**
Ensure that the character set and collation for all relevant tables and columns are consistent. Specify the collation explicitly in your queries if necessary.

**Mock Example:**
```sql
SELECT * FROM driver_info
WHERE driver_name COLLATE utf8mb4_unicode_ci = ?
```

### 5. Changes in Default Authentication Plugin

**Problem:**
MySQL 8.0 uses `caching_sha2_password` as the default authentication plugin, which may not be supported by all clients or libraries.

**Example:**
If the connection fails due to authentication issues, it can lead to queries not being executed.

**Solution:**
Change the authentication method for the user connecting to the database to `mysql_native_password`, or ensure that your client supports the new authentication method.

**Mock Example:**
```sql
ALTER USER 'username'@'host' IDENTIFIED WITH mysql_native_password BY 'password';
```

## Conclusion

After updating to MySQL 8.0 from 5.7, the TypeScript code has encountered several issues related to stricter SQL modes, changes in date and time handling, JSON data types, character set issues, and authentication methods. By addressing these issues as outlined in this report, the code can be updated to function correctly with the new database version.