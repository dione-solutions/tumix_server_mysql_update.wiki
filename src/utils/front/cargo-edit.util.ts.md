# SQL Query Update Report for TypeScript Code Post MySQL Upgrade

## Overview

After upgrading from MySQL 5.7 to 8.0, several SQL queries in the provided TypeScript code have begun to fail. This report identifies the problematic queries, describes the issues, and provides a solution to update them for compatibility with MySQL 8.0.

## Problematic Queries and Solutions

### 1. Use of `ifnull()`

**Original Query Segment:**
```sql
, ifnull(a.contract_tel,o.tel ) as contract_tel
```

**Issue:**
The `IFNULL()` function is still supported, but it's recommended to use `COALESCE()` for better compatibility and standards compliance.

**Updated Query Segment:**
```sql
, COALESCE(a.contract_tel, o.tel) as contract_tel
```

### 2. Use of `now()`

**Original Query Segment:**
```sql
AND (c.deletedAt > now() or c.deletedAt is null)
```

**Issue:**
MySQL 8.0 has stricter rules regarding handling of time and date functions. While `NOW()` is still valid, it is advisable to use `CURRENT_TIMESTAMP()` in production environments.

**Updated Query Segment:**
```sql
AND (c.deletedAt > CURRENT_TIMESTAMP() or c.deletedAt is null)
```

### 3. `GROUP_CONCAT` with `DISTINCT`

**Original Query Segment:**
```sql
group_concat(distinct(csw.sec_work_no)) as sec_work_no
```

**Issue:**
Using `DISTINCT` inside `GROUP_CONCAT()` can lead to unexpected results when there are NULL values. MySQL 8.0 is stricter about NULL handling.

**Updated Query Segment:**
```sql
GROUP_CONCAT(DISTINCT csw.sec_work_no) AS sec_work_no
```

### 4. Handling of `updatedAt` and `deletedAt` Fields

**Original Query Segment:**
```sql
AND exists (select updatedAt from (select updatedAt from cargo_material where cargo_no = $cargo_no and deletedAt is null and updatedAt = $updatedAt) as temp)
```

**Issue:**
The subquery structure may lead to performance issues and could be simplified. MySQL 8.0 optimizes queries differently than previous versions.

**Updated Query Segment:**
```sql
AND EXISTS (
    SELECT 1 
    FROM cargo_material 
    WHERE cargo_no = $cargo_no 
      AND deletedAt IS NULL 
      AND updatedAt = $updatedAt
)
```

### 5. Use of `GROUP BY` with Non-Aggregated Columns

**Original Query Segment:**
```sql
GROUP BY c.cargo_no,a.agreement_no,ctp.cargo_truck_pattern_no,sc_created.shipping_contract_no,ch.chip_no,cr.contract_request_no,cq.speed_qsha,cq.cargo_qsha_no,sai.split_amount_info_no
```

**Issue:**
MySQL 8.0 enforces stricter rules regarding `GROUP BY` clauses. All selected fields that are not aggregated must be included in the `GROUP BY`.

**Updated Query Segment:**
Ensure all non-aggregated fields in the `SELECT` clause are included in the `GROUP BY` clause.

### 6. The Use of `DELETE` in Queries

**Original Query Segment:**
```sql
UPDATE cargo_material SET deletedAt = NOW() WHERE cargo_no = $cargo_no AND deletedAt IS NULL
```

**Issue:**
While the above command is still valid, it is advisable to use `CURRENT_TIMESTAMP()` for consistency.

**Updated Query Segment:**
```sql
UPDATE cargo_material SET deletedAt = CURRENT_TIMESTAMP() WHERE cargo_no = $cargo_no AND deletedAt IS NULL
```

### 7. Use of `JOIN` Conditions

**Original Query Segment:**
```sql
INNER JOIN agreement a ON (sc_created.agreement_no = a.agreement_no AND ( a.deletedAt > now() or a.deletedAt is null))
```

**Issue:**
The same issue with `NOW()` applies here. 

**Updated Query Segment:**
```sql
INNER JOIN agreement a ON (sc_created.agreement_no = a.agreement_no AND ( a.deletedAt > CURRENT_TIMESTAMP() or a.deletedAt is null))
```

## Conclusion

The above changes should ensure that the SQL queries are compatible with MySQL 8.0. Always test these changes in a development environment before deploying to production. Additionally, review the MySQL 8.0 documentation for any other deprecated features that may affect your application's functionality.