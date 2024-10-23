# SQL Compatibility Report for Migration from MySQL 5.7 to 8.0

## Overview
After the upgrade from MySQL 5.7 to 8.0, certain SQL queries in the TypeScript code may fail due to changes in SQL syntax and behavior. This report identifies the failing queries and suggests modifications to ensure compatibility with MySQL 8.0.

---

## 1. Use of `DATE_FORMAT`

### Problem Description
The use of `DATE_FORMAT` in the SQL queries may cause issues because MySQL 8.0 enforces stricter type checking and may require explicit type casting.

### Failing Query Segment
```sql
WHERE DATE_FORMAT(s.salary_month, '%Y-%m') = $month
```

### Suggested Update
Replace `DATE_FORMAT` with `CAST` or `EXTRACT` to avoid potential type issues. 

### Updated Query Example
```sql
WHERE DATE(s.salary_month) = DATE(CONCAT($month, '-01'))
```

### Explanation
This change converts `salary_month` and the month string into date formats that can be directly compared, thus avoiding any potential issues with type mismatches.

---

## 2. Use of `IFNULL`

### Problem Description
The SQL function `IFNULL` is still supported, but MySQL 8.0 introduces the `COALESCE` function, which is more versatile and standard-compliant.

### Failing Query Segment
```sql
SUM(IFNULL(sai.fare_amount, 0))
```

### Suggested Update
Replace `IFNULL` with `COALESCE`.

### Updated Query Example
```sql
SUM(COALESCE(sai.fare_amount, 0))
```

### Explanation
`COALESCE` is ANSI SQL compliant and will ensure better compatibility with future database updates.

---

## 3. Use of `REPLACE` and `CONCAT`

### Problem Description
The SQL query utilizes `REPLACE` and `CONCAT` for string manipulation. MySQL 8.0 may have changes related to character set handling that could lead to unexpected behavior.

### Failing Query Segment
```sql
TRIM(CONCAT(d.sei, ' ', d.mei))
```

### Suggested Update
Ensure that the character set is explicitly set when dealing with string concatenation.

### Updated Query Example
```sql
TRIM(CONCAT(CAST(d.sei AS CHAR CHARACTER SET utf8mb4), ' ', CAST(d.mei AS CHAR CHARACTER SET utf8mb4)))
```

### Explanation
By specifying the character set explicitly, you avoid issues related to default character set changes in MySQL 8.0.

---

## 4. Use of `AND` in `WHERE` Clauses

### Problem Description
The use of `AND` in dynamic query building may lead to unexpected behavior if not handled properly. MySQL 8.0 may enforce stricter rules on how conditions are combined.

### Failing Query Segment
```sql
whereConditions.push('and d.allowance_set_no = :allowance_set_no');
```

### Suggested Update
Ensure that the dynamic conditions are properly managed to avoid SQL injection and ensure compatibility.

### Updated Query Example
```typescript
if (allowanceSetNo !== undefined) {
    whereConditions.push('AND d.allowance_set_no = :allowance_set_no');
}
```

### Explanation
By checking for `undefined`, you can prevent adding unnecessary conditions that could lead to SQL errors.

---

## 5. Use of `FORCE` in DELETE Operations

### Problem Description
Using `force: true` in `destroy` operations may lead to issues if the table has foreign key constraints.

### Failing Query Segment
```typescript
force: true, // 物理削除
```

### Suggested Update
Evaluate whether physical deletion is necessary and consider using soft deletes or handling foreign key constraints properly.

### Updated Query Example
```typescript
// Consider removing force if foreign key constraints are present
```

### Explanation
Removing `force: true` ensures that foreign key constraints are respected, thus preventing potential data integrity issues.

---

## Conclusion
The migration from MySQL 5.7 to 8.0 requires careful consideration of SQL syntax and behavior changes. By addressing the identified issues in the queries, you can ensure that the application continues to function correctly with the new database version. Each suggested update aims to enhance compatibility and maintain best practices in SQL query construction.