# Report on SQL Queries Failing Due to MySQL Upgrade from 5.7 to 8.0

The upgrade from MySQL 5.7 to 8.0 has introduced several changes that may lead to SQL queries in the provided TypeScript code failing. Below is a detailed report on the problematic queries, their issues, and how they can be updated to work with MySQL 8.0.

## 1. Use of `$variable` Syntax in Queries

### Problem Description:
The SQL queries in the code are using the `$variable` syntax for binding parameters. This syntax is not supported in MySQL 8.0, which prefers the `:variable` syntax for named parameters or the `?` placeholder for positional parameters.

### Example Query:
```sql
SELECT
  cr.contract_request_no AS contract_request_no
FROM chip AS c
LEFT OUTER JOIN contract_request AS cr ON cr.r_shipping_contract_no = c.shipping_contract_no AND ( cr.deletedAt > now() OR cr.deletedAt IS NULL )
WHERE
  c.chip_no = $chip_no
  AND ( c.deletedAt > now() OR c.deletedAt IS NULL )
```

### Updated Query:
```sql
SELECT
  cr.contract_request_no AS contract_request_no
FROM chip AS c
LEFT OUTER JOIN contract_request AS cr ON cr.r_shipping_contract_no = c.shipping_contract_no AND ( cr.deletedAt > now() OR cr.deletedAt IS NULL )
WHERE
  c.chip_no = :chip_no
  AND ( c.deletedAt > now() OR c.deletedAt IS NULL )
```

### Changes Needed:
Replace `$chip_no` with `:chip_no` in all SQL queries and ensure that the binding in the `sequelize.query` method uses named parameters.

## 2. Changes to `now()` Function

### Problem Description:
The `now()` function behavior has been updated in MySQL 8.0. If the queries rely on this function in a way that might conflict with the new behavior, it can lead to unexpected results.

### Example Query:
```sql
AND ( c.deletedAt > now() OR c.deletedAt IS NULL )
```

### Updated Query:
```sql
AND ( c.deletedAt > CURRENT_TIMESTAMP OR c.deletedAt IS NULL )
```

### Changes Needed:
Update all instances of `now()` to `CURRENT_TIMESTAMP` to ensure compatibility with MySQL 8.0.

## 3. Handling of `LEFT OUTER JOIN` with NULL Checks

### Problem Description:
MySQL 8.0 has stricter rules regarding NULL checks in JOIN conditions. Queries that rely on checking NULLs in JOINs may cause issues.

### Example Query:
```sql
LEFT OUTER JOIN contract_request AS cr ON cr.shipping_request_no = sr.shipping_request_no AND ( cr.deletedAt > now() OR cr.deletedAt IS NULL )
```

### Updated Query:
```sql
LEFT OUTER JOIN contract_request AS cr ON cr.shipping_request_no = sr.shipping_request_no AND ( cr.deletedAt IS NULL OR cr.deletedAt > CURRENT_TIMESTAMP )
```

### Changes Needed:
Ensure that all JOIN conditions that check for deleted or NULL records are updated to reflect the new syntax.

## 4. Use of `IFNULL` and `CASE WHEN`

### Problem Description:
The use of `IFNULL` and `CASE WHEN` structures should be verified for correctness as MySQL 8.0 may enforce stricter interpretations.

### Example Query:
```sql
CASE WHEN sc.created_cargo_no IS NOT NULL THEN clp_end.postal_no
```

### Updated Query:
```sql
CASE WHEN sc.created_cargo_no IS NOT NULL THEN clp_end.postal_no ELSE NULL END
```

### Changes Needed:
Review all such constructs to ensure they are complete and correctly formatted.

## Conclusion

The upgrade to MySQL 8.0 has introduced changes that require careful adjustments to the SQL queries in the provided TypeScript code. The main areas of concern are the parameter binding syntax, the use of `now()`, NULL checks in JOIN conditions, and the handling of `IFNULL` and `CASE WHEN` constructs. 

To ensure compatibility, it is recommended to:

1. Replace `$variable` with `:variable` in all queries.
2. Change instances of `now()` to `CURRENT_TIMESTAMP`.
3. Review JOIN conditions for NULL checks and adjust accordingly.
4. Ensure that all `IFNULL` and `CASE WHEN` statements are properly formatted.

These updates will help ensure that the code functions correctly with MySQL 8.0 and avoids potential errors during execution.