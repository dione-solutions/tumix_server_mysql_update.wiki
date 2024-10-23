# Report: SQL Query Updates for MySQL 8.0 Compatibility

The following report details the issues encountered in the provided TypeScript code after upgrading the MySQL database from version 5.7 to version 8.0. Each identified problem is accompanied by a mocked example and recommendations for updating the SQL queries to ensure compatibility with the new database version.

## 1. **Usage of `CURRENT_TIMESTAMP()`**

### Problem:
In MySQL 8.0, the function `CURRENT_TIMESTAMP()` should not be used with parentheses in certain contexts, particularly in comparisons. The code uses it in several places, which may lead to unexpected results or errors.

### Affected Queries:
```sql
AND ( offices.stop_date >= CURRENT_TIMESTAMP () OR offices.stop_date IS NULL )
```

### Mocked Example:
```sql
-- Incorrect
SELECT * FROM offices WHERE stop_date >= CURRENT_TIMESTAMP() OR stop_date IS NULL;

-- Correct
SELECT * FROM offices WHERE stop_date >= CURRENT_TIMESTAMP OR stop_date IS NULL;
```

### Recommendation:
Remove parentheses from `CURRENT_TIMESTAMP()` wherever it appears in comparisons.

### Updated Code Snippet:
```ts
AND ( offices.stop_date >= CURRENT_TIMESTAMP OR offices.stop_date IS NULL )
```

---

## 2. **Use of `NOW()`**

### Problem:
Similar to `CURRENT_TIMESTAMP()`, the function `NOW()` should also be used without parentheses in comparisons.

### Affected Queries:
```sql
AND ( clpMIN.deletedAt > NOW() OR clpMIN.deletedAt IS NULL )
```

### Mocked Example:
```sql
-- Incorrect
SELECT * FROM cargo_load_place WHERE deletedAt > NOW() OR deletedAt IS NULL;

-- Correct
SELECT * FROM cargo_load_place WHERE deletedAt > NOW OR deletedAt IS NULL;
```

### Recommendation:
Remove parentheses from `NOW()` wherever it appears in comparisons.

### Updated Code Snippet:
```ts
AND ( clpMIN.deletedAt > NOW OR clpMIN.deletedAt IS NULL )
```

---

## 3. **Use of `FIND_IN_SET` with `STRING_AGG`**

### Problem:
The use of `FIND_IN_SET` may not be the most efficient approach in MySQL 8.0. Instead, consider using `JSON_ARRAY` or `STRING_AGG` for improved performance and clarity.

### Affected Queries:
```sql
FIND_IN_SET(offices.prefecture_no, '${condAreaSearch}')
```

### Mocked Example:
```sql
-- Current usage
SELECT * FROM offices WHERE FIND_IN_SET(prefecture_no, '1,2,3');

-- Recommended usage (assuming JSON_ARRAY)
SELECT * FROM offices WHERE pref_no IN (JSON_ARRAY(1, 2, 3));
```

### Recommendation:
Refactor the query to use `JSON_ARRAY` or another suitable alternative.

### Updated Code Snippet:
```ts
condAreaSearch = `AND (offices.prefecture_no IN (${condAreaSearch}))`;
```

---

## 4. **Deprecation of Implicit Default Values**

### Problem:
MySQL 8.0 has deprecated the use of implicit default values for certain data types. Ensure that all defaults are explicitly defined.

### Affected Queries:
```sql
AND (Demand.deletedAt > CURRENT_TIMESTAMP() OR Demand.deletedAt IS NULL)
```

### Mocked Example:
```sql
-- Implicit default
SELECT * FROM Demand WHERE deletedAt IS NULL;

-- Explicit default
SELECT * FROM Demand WHERE deletedAt IS NULL OR deletedAt = '1970-01-01 00:00:00';
```

### Recommendation:
Explicitly define defaults in queries where applicable.

### Updated Code Snippet:
```ts
AND (Demand.deletedAt IS NULL OR Demand.deletedAt = '1970-01-01 00:00:00')
```

---

## 5. **Use of `LIKE` with Wildcards**

### Problem:
The handling of `LIKE` with wildcards may lead to SQL injection vulnerabilities if user input is not sanitized properly. 

### Affected Queries:
```ts
condAddress1 = "and offices.address_1 LIKE $address_1"
```

### Mocked Example:
```sql
-- Current usage
SELECT * FROM offices WHERE address_1 LIKE '%user_input%';

-- Recommended usage (parameterized)
SELECT * FROM offices WHERE address_1 LIKE CONCAT('%', :address_1, '%');
```

### Recommendation:
Ensure that all `LIKE` queries use parameterized inputs to prevent SQL injection.

### Updated Code Snippet:
```ts
condAddress1 = "and offices.address_1 LIKE CONCAT('%', :address_1, '%')";
```

---

## Conclusion

The above sections identify the SQL queries in the provided TypeScript code that are likely to fail after upgrading to MySQL 8.0. By making the recommended changes, the code will be better aligned with the new database version’s standards and practices. It is essential to test the updated queries thoroughly to ensure they perform as expected in the new environment.