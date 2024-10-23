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
The `$` prefix for bind variables is generally used in PostgreSQL and may not be recognized in MySQL 8.0. MySQL uses `?` as a placeholder for parameters.

### Suggested Fix
Change the bind variable syntax from `$variable_name` to `?` and update the bind values accordingly.

### Example Update
In the `searchDesktopNoticeUser` method:
```sql
condCorporationName = " AND (o.corporation_name LIKE ? OR o.corporation_name_kana LIKE ?)";
...
let bind = [
    '%' + searchItem.corporation_name + '%',
    '%' + searchItem.corporation_name + '%',
    ...
];
```

## 3. **FIND_IN_SET Function Behavior**

### Problem
The behavior of `FIND_IN_SET` may not change, but it’s good practice to ensure that the values being passed are sanitized and properly formatted. MySQL 8.0 is more strict regarding data integrity.

### Suggested Fix
Ensure that `condFromAreaSearch` is constructed safely to avoid SQL injection and ensure valid input.

### Example Update
```ts
if (isArray(searchItem.pref_no_list) && searchItem.pref_no_list.length > 0) {
    const sanitizedPrefNoList = searchItem.pref_no_list.map(item => {
        if (item > 0 && item < 48) return item;
        throw new ApplicationError(ApplicationError.MSG_INVALID_DATA);
    }).join(',');
    
    condFromAreaSearch = ` AND FIND_IN_SET(o.prefecture_no, ?)`;
}
```

## 4. **Using `NOW()` in INSERT Statements**

### Problem
Using `NOW()` in SQL statements is still valid in MySQL 8.0, but if there are timezone issues or the server time is not set correctly, it may lead to unexpected results.

### Suggested Fix
Consider using `CURRENT_TIMESTAMP` instead of `NOW()` for consistency and to avoid potential issues with server time.

### Example Update
In the `saveSendLog` and `saveSendTargetLog` methods:
```sql
INSERT INTO desktop_notice (
    ...
    createdAt
) VALUES (
    ...,
    CURRENT_TIMESTAMP
);
```

## 5. **Improper Handling of NULL Values**

### Problem
In MySQL 8.0, comparisons with NULL values may lead to unexpected results if not handled correctly. Ensure that NULL checks are explicitly stated.

### Suggested Fix
Use `IS NULL` or `IS NOT NULL` for explicit checks rather than relying on implicit behavior.

### Example Update
In the `selectOtherToken` method:
```sql
WHERE uwpi.web_token IS NOT NULL AND uwpi.web_token <> ?
```

## Conclusion

The upgrade from MySQL 5.7 to 8.0 introduces several changes that can affect SQL queries in the provided TypeScript code. By addressing the issues outlined in this report, you can ensure compatibility with the new database version and improve the overall robustness of your application. 

Make sure to test all changes thoroughly in a staging environment before deploying to production to ensure that no new issues arise.