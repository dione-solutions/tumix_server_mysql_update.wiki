# SQL Queries Compatibility Report for MySQL 8.0 Upgrade

## Overview
The upgrade from MySQL 5.7 to 8.0 introduces several changes that can affect the SQL queries used in the application. The following report details the identified queries in the provided TypeScript code that may fail due to these changes. Each entry includes a description of the problem, a mocked example, and recommendations for updating the query to ensure compatibility with MySQL 8.0.

---

### 1. **`findBaseDayCloseDayForPayment` Method**

#### Original Query:
```sql
SELECT
    (
    CASE
        WHEN s.payment_flag = 0
        THEN o.base_date
        WHEN s.payment_flag = 1
        THEN s.individual_base_date
        END
    ) AS base_date,
    (
    CASE
        WHEN s.payment_flag = 0
        THEN o.close_date
        WHEN s.payment_flag = 1
        THEN s.individual_close_date
        END
    ) AS close_date
FROM
    supplier s
    INNER JOIN office o
    ON s.supplier_no = $supplier_no
    AND s.office_no = $office_no
```

#### Problem:
In MySQL 8.0, the handling of `NULL` values in `JOIN` conditions may lead to different results if the columns being compared contain `NULL` values. If `supplier_no` or `office_no` is `NULL`, the join may result in unexpected behavior.

#### Mocked Example:
```sql
-- Assuming supplier_no or office_no is NULL
SELECT * FROM supplier s
INNER JOIN office o ON s.supplier_no = NULL AND s.office_no = NULL;
```

#### Recommended Update:
Use `IS NULL` checks to ensure that `NULL` values are handled correctly. Modify the `ON` clause as follows:

```sql
ON (s.supplier_no = $supplier_no OR $supplier_no IS NULL)
AND (s.office_no = $office_no OR $office_no IS NULL)
```

---

### 2. **`getEditFlagForTruckDate` Method**

#### Original Query:
```sql
SELECT
    c.chip_no,
    sr.shipping_request_no,
    tn.truck_negotiation_no,
    a.agreement_no,
    tq.truck_qka_no
FROM shipping_request AS sr
LEFT OUTER JOIN chip AS c ON c.shipping_request_no = sr.shipping_request_no AND c.chip_area = 1 AND c.deletedAt IS NULL
LEFT OUTER JOIN truck_negotiation AS tn ON tn.truck_detail_no IN( sr.created_truck_detail_no, sr.sales_truck_detail_no ) AND tn.truck_negotiation_status = 30 AND tn.deletedAt IS NULL
LEFT OUTER JOIN agreement AS a ON a.truck_negotiation_no = tn.truck_negotiation_no AND a.agreement_status != 11
LEFT OUTER JOIN truck_qka AS tq ON tq.truck_detail_no IN( sr.created_truck_detail_no, sr.sales_truck_detail_no ) AND tq.qka_status = 1 AND tq.deletedAt IS NULL
WHERE
    sr.shipping_request_no = $shippingRequestNo
```

#### Problem:
The use of `LEFT OUTER JOIN` with conditions that reference `deletedAt` may cause issues if the `deletedAt` column is not indexed, leading to performance degradation in MySQL 8.0.

#### Mocked Example:
```sql
-- If deletedAt is not indexed
SELECT * FROM shipping_request sr
LEFT OUTER JOIN chip c ON c.shipping_request_no = sr.shipping_request_no AND c.deletedAt IS NULL;
```

#### Recommended Update:
Ensure that the `deletedAt` columns are indexed. Additionally, consider using a subquery to filter out deleted records before performing the join:

```sql
LEFT OUTER JOIN (SELECT * FROM chip WHERE deletedAt IS NULL) AS c ON c.shipping_request_no = sr.shipping_request_no
```

---

### 3. **Use of `NOW()` in Queries**

#### Original Query:
```sql
AND (s.deletedAt IS NULL OR s.deletedAt > NOW())
```

#### Problem:
In MySQL 8.0, the behavior of `NOW()` may differ based on time zones and server settings. Queries that rely on the current time may yield inconsistent results if the server's time zone is not set correctly.

#### Mocked Example:
```sql
-- If the server time zone is not set correctly
SELECT * FROM supplier WHERE deletedAt > NOW();
```

#### Recommended Update:
Use the `CURRENT_TIMESTAMP` function instead, which is more explicit in its intent:

```sql
AND (s.deletedAt IS NULL OR s.deletedAt > CURRENT_TIMESTAMP)
```

---

### 4. **Binding Variables in Queries**

#### Original Query:
```sql
return await sequelize.query(sql, {
    type: QueryTypes.SELECT,
    bind: {
        office_no: officeNo,
        supplier_no: supplierNo
    },
})
```

#### Problem:
Binding variables with `sequelize` requires careful attention to ensure that they are properly sanitized and perform as expected in MySQL 8.0.

#### Mocked Example:
```sql
-- If improperly bound, it could lead to SQL injection
SELECT * FROM supplier WHERE supplier_no = $supplier_no;
```

#### Recommended Update:
Ensure that the binding is done through parameterized queries to prevent SQL injection:

```sql
return await sequelize.query(sql, {
    type: QueryTypes.SELECT,
    replacements: {
        office_no: officeNo,
        supplier_no: supplierNo
    },
})
```

---

### Conclusion

The migration from MySQL 5.7 to 8.0 requires careful consideration of SQL query structures, especially regarding handling of `NULL` values, indexing, time functions, and parameter binding. By implementing the recommended updates, the application's SQL queries can be made compatible with MySQL 8.0, ensuring consistent and reliable performance.