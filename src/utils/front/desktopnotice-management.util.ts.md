# Report on SQL Query Failures After MySQL Upgrade from 5.7 to 8.0

This report identifies SQL queries in the provided TypeScript code that may fail due to changes in MySQL 8.0, particularly concerning reserved keywords, syntax, and behavior. Each query's potential issues are described, along with suggested fixes and examples.

## 1. **Date Formatting in SELECT Queries**

### Problem
The use of `DATE_FORMAT` in the `selectNotice` method may lead to unexpected results if the `createdAt` field is not properly indexed or if there are any timezone issues. MySQL 8.0 has stricter requirements for date handling.

### Suggested Fix
Ensure that the `createdAt` field is indexed, and consider using `CAST` instead of `DATE_FORMAT` for better compatibility.

### Example Update
```sql
SELECT dn.send_no, 
       dn.send_title,
       dn.send_message,
       dn.send_url,
       CAST(dn.createdAt AS CHAR) as send_datetime,
       CONCAT(mg.last_name, mg.first_name) as manager_name 
...
```

## 2. **Use of `$` for Bind Variables**

### Problem
The `$` prefix for bind variables is generally used in PostgreSQL and may not be recognized in MySQL. MySQL uses `?` as placeholders for prepared statements.

### Suggested Fix
Change all instances of `$variable` to `?` and adjust the bind parameters accordingly.

### Example Update
**Before:**
```sql
WHERE o.prefecture_no = $prefecture_no
```
**After:**
```sql
WHERE o.prefecture_no = ?
```

### Bind Update
```javascript
let bind = {
    ...
    prefecture_no: searchItem.prefecture_no,
    ...
}
```

## 3. **String Concatenation in SQL**

### Problem
The use of string concatenation (e.g., using `+`) can lead to syntax errors. MySQL 8.0 has improved handling of strings and may require explicit casting.

### Suggested Fix
Use `CONCAT()` for concatenating strings.

### Example Update
**Before:**
```sql
condUserName += `
    AND (last_name like $${bname} OR ...)
```
**After:**
```sql
condUserName += `
    AND (last_name LIKE ? OR ...)
```

## 4. **Handling NULL Values in Conditions**

### Problem
MySQL 8.0 has stricter handling of NULL values in conditions. Queries that assume NULL values will be handled without explicit checks may fail.

### Suggested Fix
Explicitly check for NULL values using `IS NULL` or `IS NOT NULL`.

### Example Update
**Before:**
```sql
WHERE (usr.deletedAt IS NULL OR usr.deletedAt > now())
```
**After:**
```sql
WHERE (usr.deletedAt IS NULL OR usr.deletedAt > NOW())
```

## 5. **FIND_IN_SET Function Behavior**

### Problem
The `FIND_IN_SET` function may behave differently in MySQL 8.0 due to stricter data type checks.

### Suggested Fix
Ensure that the input to `FIND_IN_SET` is of the correct type and properly formatted.

### Example Update
```sql
AND FIND_IN_SET(o.prefecture_no, ?)
```

### Bind Update
```javascript
condFromAreaSearch = `
AND FIND_IN_SET(o.prefecture_no, ?)
`;
bind['area_list'] = condFromAreaSearch; // Ensure it's properly formatted
```

## 6. **INSERT Statement Syntax for Bind Variables**

### Problem
Using `$` for bind variables in the `INSERT` statements may lead to syntax errors.

### Suggested Fix
Change the `$` variables to `?` placeholders.

### Example Update
**Before:**
```sql
INSERT INTO desktop_notice (...) VALUES ($send_title, $send_message, ...)
```
**After:**
```sql
INSERT INTO desktop_notice (...) VALUES (?, ?, ...)
```

### Bind Update
```javascript
bind: {
    send_title: SendInfo.title,
    send_message: SendInfo.message,
    ...
}
```

## 7. **Deprecated or Changed Functions**

### Problem
MySQL 8.0 has deprecated some functions and changed the behavior of others. Ensure that all functions used are supported.

### Suggested Fix
Check the MySQL documentation for any deprecated functions and replace them with their recommended alternatives.

### Example
Replace any deprecated functions with their updated counterparts as per MySQL 8.0 documentation.

## Conclusion

The transition from MySQL 5.7 to 8.0 introduces several potential pitfalls in SQL queries, especially concerning bind variable syntax, date handling, and string manipulation. By following the suggested fixes outlined in this report, the provided TypeScript code can be updated to function correctly with MySQL 8.0. It is also advisable to run unit tests after making these changes to ensure the correctness of the queries.