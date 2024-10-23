# Report on SQL Query Failures after Database Upgrade from MySQL 5.7 to 8.0

## Overview
After upgrading the SQL database from version 5.7 to 8.0, several SQL queries within the TypeScript code may fail due to changes in SQL syntax, default settings, or deprecated features. This report identifies the segments of code that are likely to fail, describes the problems, and provides examples of how to update the queries to work with MySQL 8.0.

## Identified Issues

### 1. **Deprecation of `GROUP BY` Behavior**
#### Problem
In MySQL 5.7, the `ONLY_FULL_GROUP_BY` SQL mode was not enabled by default. However, in MySQL 8.0, this mode is enabled by default, which requires that all columns in the `SELECT` clause must either be aggregated or included in the `GROUP BY` clause.

#### Affected Query Segment
```ts
const result = await ExternalFileDeleteUtil.selectLogHrGeneral(periodDays, session.office_no, rj.beforeNo, rj.afterNo);
```

#### Example Update
Ensure that every column in the `SELECT` statement is either aggregated or included in the `GROUP BY` clause.

**Before:**
```sql
SELECT office_no, COUNT(*) FROM logs GROUP BY office_no;
```

**After:**
```sql
SELECT office_no, COUNT(*) as log_count FROM logs GROUP BY office_no;
```

### 2. **Changes in JSON Functions**
#### Problem
MySQL 8.0 introduced changes to JSON functions, making some of the previous functions deprecated. If the code uses JSON functions like `JSON_EXTRACT`, it may need to be updated.

#### Affected Query Segment
Any segment that uses JSON-related functions from the `ExternalFileDeleteUtil`.

#### Example Update
Replace deprecated functions with their updated equivalents.

**Before:**
```sql
SELECT JSON_EXTRACT(data, '$.field') FROM my_table;
```

**After:**
```sql
SELECT JSON_UNQUOTE(JSON_EXTRACT(data, '$.field')) FROM my_table;
```

### 3. **Default Authentication Plugin Changes**
#### Problem
MySQL 8.0 uses `caching_sha2_password` as the default authentication plugin, which may cause issues if the application or libraries do not support it.

#### Affected Segment
This might not be a direct code segment but relates to the database connection setup.

#### Example Update
Change the user account to use `mysql_native_password` if necessary.

**Before:**
```sql
CREATE USER 'user'@'host' IDENTIFIED WITH caching_sha2_password BY 'password';
```

**After:**
```sql
CREATE USER 'user'@'host' IDENTIFIED WITH mysql_native_password BY 'password';
```

### 4. **Changes in `Performance Schema`**
#### Problem
Performance Schema has been enhanced in MySQL 8.0, which may lead to discrepancies in monitoring and logging.

#### Affected Query Segment
Performance logging queries that rely on old schema structures.

#### Example Update
Update the queries to use the new structures provided in the updated Performance Schema.

**Before:**
```sql
SELECT * FROM performance_schema.events_statements_summary_by_digest;
```

**After:**
```sql
SELECT * FROM performance_schema.events_statements_summary_by_digest WHERE schema_name = 'your_schema_name';
```

### 5. **Strict SQL Mode**
#### Problem
MySQL 8.0 has more strict SQL modes by default, which may lead to errors for queries that are not compliant.

#### Affected Query Segment
Any segment performing inserts or updates without appropriate data validation.

#### Example Update
Make sure that all data types match and are validated before executing the queries.

**Before:**
```sql
INSERT INTO my_table (id, name) VALUES (1, NULL);
```

**After:**
```sql
INSERT INTO my_table (id, name) VALUES (1, 'default_name') ON DUPLICATE KEY UPDATE name = 'default_name';
```

## Conclusion
The migration from MySQL 5.7 to 8.0 introduces several changes that can affect the SQL queries in the TypeScript code. The common issues include stricter SQL modes, deprecated functions, and changes in JSON handling. It is essential to review and update each affected SQL query to ensure compatibility with the new database version. The examples provided should serve as a guideline for making the necessary updates.