# Report on SQL Query Failures After MySQL Upgrade from 5.7 to 8.0

The following report outlines SQL queries in the provided TypeScript code that are likely to fail after upgrading from MySQL 5.7 to 8.0. Each query is described, along with a mocked example and an explanation of how to update it to work with MySQL 8.0.

## 1. Queries Using `NOW()`

### Problem Description
In MySQL 8.0, the behavior of the `NOW()` function might change in certain contexts, particularly with regard to the handling of timezone differences and the precision of datetime values.

### Example
```sql
AND (tn.deletedAt IS NULL OR tn.deletedAt > NOW())
```

### Update Recommendation
To ensure compatibility with MySQL 8.0, replace `NOW()` with `CURRENT_TIMESTAMP` for clearer intent. Also, ensure that your application handles timezone correctly if necessary.

#### Updated Query
```sql
AND (tn.deletedAt IS NULL OR tn.deletedAt > CURRENT_TIMESTAMP)
```

---

## 2. Queries Using `deletedAt IS NULL OR deletedAt > NOW()`

### Problem Description
Similar to the first issue, using `NOW()` in this context can lead to unexpected results due to timezone handling.

### Example
```sql
AND (c.deletedAt IS NULL OR c.deletedAt > NOW())
```

### Update Recommendation
Replace `NOW()` with `CURRENT_TIMESTAMP` for clarity and to avoid potential issues related to timezone.

#### Updated Query
```sql
AND (c.deletedAt IS NULL OR c.deletedAt > CURRENT_TIMESTAMP)
```

---

## 3. Queries with `paranoid: false`

### Problem Description
The `paranoid` option in Sequelize allows for soft deletes, where records are not actually deleted but instead marked with a `deletedAt` timestamp. In MySQL 8.0, there may be stricter checks on how NULL values are handled in comparisons.

### Example
```ts
const office = await Office.findByPk(officeNo, {paranoid: false, transaction: tran});
```

### Update Recommendation
Ensure that the application logic correctly handles soft deletes and that queries are structured to avoid ambiguity with NULLs.

#### Updated Query
```ts
const office = await Office.findOne({
  where: {
    office_no: officeNo,
    deletedAt: null // Explicitly check for NULL
  },
  transaction: tran
});
```

---

## 4. Use of `GROUP BY` with Non-Aggregated Columns

### Problem Description
In MySQL 8.0, only the columns in the `GROUP BY` clause or those used in aggregate functions can be selected in the `SELECT` statement. Queries that do not comply will result in errors.

### Example
```sql
SELECT
  DATE_FORMAT(cl.load_date,'%m/%d') load_date, ic.item_name
FROM
  cargo cg
  INNER JOIN item_category ic ON cg.item_category_no = ic.item_category_no
GROUP BY cl.load_date, ic.item_name
```

### Update Recommendation
Ensure that all columns in the `SELECT` statement are either aggregated or included in the `GROUP BY` clause.

#### Updated Query
```sql
SELECT
  DATE_FORMAT(cl.load_date,'%m/%d') AS load_date, 
  ic.item_name
FROM
  cargo cg
  INNER JOIN item_category ic ON cg.item_category_no = ic.item_category_no
WHERE
  cg.deletedAt IS NULL
GROUP BY 
  load_date, ic.item_name
```

---

## 5. Usage of `IFNULL`

### Problem Description
The `IFNULL` function should be checked for compatibility, as behavior could change with NULL handling in MySQL 8.0.

### Example
```sql
IFNULL( IFNULL( o.corporation_name, s.corporation_name ), o2.corporation_name )
```

### Update Recommendation
Consider using `COALESCE` for better readability and to ensure compatibility.

#### Updated Query
```sql
COALESCE(o.corporation_name, s.corporation_name, o2.corporation_name)
```

---

## Conclusion

Updating the SQL queries as outlined above will help ensure compatibility with MySQL 8.0. The changes focus on improving clarity, ensuring proper handling of NULL values, and compliance with stricter SQL standards introduced in the new version. Testing should be conducted after the updates to confirm that the application behaves as expected.