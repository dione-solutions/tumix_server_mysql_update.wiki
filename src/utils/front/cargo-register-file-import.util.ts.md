# SQL Query Update Report for Migration from MySQL 5.7 to 8.0

## Overview
This report identifies SQL queries in the provided TypeScript code that are failing due to changes in MySQL from version 5.7 to version 8.0. Each section outlines the problem, provides a mocked example, and suggests how to update the query to ensure compatibility with MySQL 8.0.

## Failing Queries

### 1. **Use of `$` for Binding Variables**
**Problem:**
In MySQL 8.0, the use of `$` for binding variables in queries is not supported. Instead, named parameters should be replaced with `?` placeholders or the use of Sequelize's binding syntax should be modified.

**Example:**
```sql
WHERE
    bf.created_user_no = $userNo
```

**Updated Query:**
```sql
WHERE
    bf.created_user_no = ?
```
**Explanation:**
When using Sequelize, parameters should be passed as an array. The above query should be updated in the code to use `?` and provide the parameter in the query execution method.

### 2. **Use of `now()` Function**
**Problem:**
The `now()` function in the context of conditions is valid, but care needs to be taken to ensure that it is working correctly. In MySQL 8.0, using `CURRENT_TIMESTAMP` can sometimes yield more predictable results.

**Example:**
```sql
AND ( o.stop_date > now() OR o.stop_date IS NULL )
```

**Updated Query:**
```sql
AND ( o.stop_date > CURRENT_TIMESTAMP OR o.stop_date IS NULL )
```

**Explanation:**
To ensure compatibility and clarity, replace `now()` with `CURRENT_TIMESTAMP` in conditional statements.

### 3. **Use of `LEFT OUTER JOIN` with `NULL` Checks**
**Problem:**
MySQL 8.0 has stricter rules regarding the treatment of `NULL` values in joins. The queries using `LEFT OUTER JOIN` should ensure that checks against `NULL` do not lead to ambiguous results.

**Example:**
```sql
LEFT OUTER JOIN office AS o ON o.office_no = co.office_no 
                            AND ( o.stop_date > now() OR o.stop_date IS NULL )
```

**Updated Query:**
```sql
LEFT OUTER JOIN office AS o ON o.office_no = co.office_no 
                            AND ( o.stop_date IS NULL OR o.stop_date > CURRENT_TIMESTAMP )
```

**Explanation:**
Rearranging the conditions can help avoid any ambiguities and ensure that the logic is clear and compliant with MySQL 8.0.

### 4. **Handling of `deletedAt` Timestamps**
**Problem:**
In MySQL 8.0, the handling of soft deletes (like `deletedAt`) should be consistent. The comparison should be more robust to avoid potential pitfalls that arise from data type changes or timezone issues.

**Example:**
```sql
AND ( co.deletedAt > now() OR co.deletedAt IS NULL )
```

**Updated Query:**
```sql
AND ( co.deletedAt IS NULL OR co.deletedAt > CURRENT_TIMESTAMP )
```

**Explanation:**
As with the previous examples, using `CURRENT_TIMESTAMP` and ensuring the order of conditions can help maintain clarity and prevent logical errors.

### 5. **String Interpolation in SQL Queries**
**Problem:**
Interpolating values (like `${cooperate_cargo_nos}`) directly into SQL queries can lead to SQL injection vulnerabilities. This practice should be replaced with parameterized queries.

**Example:**
```sql
WHERE
    c.cooperate_cargo_no IN( ${ cooperate_cargo_nos } )
```

**Updated Query:**
```sql
WHERE
    c.cooperate_cargo_no IN( ? )
```

**Explanation:**
In Sequelize, instead of interpolating directly into the SQL, use an array of parameters to securely pass values to the query.

## Conclusion
The migration from MySQL 5.7 to 8.0 introduces several changes that affect the handling of SQL queries in the provided TypeScript code. By following the suggested updates, you can ensure that the queries remain functional and secure in the new database environment. Always test the updated queries thoroughly to confirm that they yield the expected results in the new version.