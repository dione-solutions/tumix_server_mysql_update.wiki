# SQL Compatibility Report for Migration from MySQL 5.7 to 8.0

This report identifies SQL queries in the provided TypeScript code that may fail after migrating from MySQL 5.7 to 8.0. Each section contains a description of the issue, an example of the failing query, and recommendations for resolving the problem.

## 1. Use of `IFNULL`

### Problem
The use of `IFNULL()` is generally compatible; however, MySQL 8.0 introduces more robust NULL handling with the `COALESCE()` function. Although `IFNULL()` will still work, it is recommended to transition to `COALESCE()` for better compatibility with future versions.

### Example
```sql
SELECT IFNULL(item_category_text,'') AS item_category_text
```

### Update
Change `IFNULL` to `COALESCE`:

```sql
SELECT COALESCE(item_category_text, '') AS item_category_text
```

---

## 2. Use of Subqueries in `JOIN`

### Problem
MySQL 8.0 has stricter parsing rules and optimizations for subqueries, which may lead to unexpected results or failures especially if the subquery is not well-formed.

### Example
```sql
LEFT JOIN ( SELECT office_no, MAX(tweets_datetime) AS tweets_datetime 
            FROM company_tweets 
            WHERE deletedAt IS NULL 
            GROUP BY office_no ) twd
```

### Update
Ensure that the subqueries are correctly formed, and consider using Common Table Expressions (CTEs) for better readability and maintainability:

```sql
WITH tweets AS (
    SELECT office_no, MAX(tweets_datetime) AS tweets_datetime 
    FROM company_tweets 
    WHERE deletedAt IS NULL 
    GROUP BY office_no
)
LEFT JOIN tweets twd ON oc.office_no = twd.office_no
```

---

## 3. Unused Bind Parameters

### Problem
In the `applyTweets` method, the query uses `$office_no`, `$tweets`, and `$user_no` but does not bind these parameters correctly. This can lead to SQL injection vulnerabilities and runtime errors.

### Example
```sql
VALUES (
    $office_no, 
    NOW(), 
    $tweets, 
    ...
)
```

### Update
Switch from using `$parameter` syntax to using `:parameter` for Sequelize binding:

```sql
VALUES (
    :office_no, 
    NOW(), 
    :tweets, 
    ...
)
```
And update the binding object accordingly:

```ts
bind: {
    office_no: office_no,
    user_no: user_no,
    tweets: tweets,
}
```

---

## 4. Deprecated `GROUP BY` Behavior

### Problem
MySQL 8.0 enforces stricter rules on `GROUP BY` clauses. Fields in the `SELECT` list must either be aggregated or included in the `GROUP BY` clause.

### Example
```sql
GROUP BY office_no, truck_type_no, truck_model_no
```

### Update
Ensure that all selected fields are either aggregated or included in the `GROUP BY`:

```sql
SELECT 
    office_no, 
    truck_type_no, 
    truck_model_no
FROM truck
WHERE deletedAt IS NULL 
AND office_no = ${office_no}
GROUP BY office_no, truck_type_no, truck_model_no
```

---

## 5. Use of `NOW()`

### Problem
The function `NOW()` is still valid; however, be aware of potential changes in how time zones are handled in MySQL 8.0. Ensure that your server and database time zone settings align with your application needs.

### Example
```sql
NOW()
```

### Update
If time zone consistency is a concern, explicitly set the time zone in your queries or application settings.

```sql
SET time_zone = 'UTC'; -- or your desired timezone
```

---

## Conclusion

The above changes should help ensure that the SQL queries in your TypeScript code are compatible with MySQL 8.0. Always test your queries after making updates to confirm that they behave as expected. Additionally, consider reviewing MySQL 8.0 documentation for any new features or changes that could impact your application.