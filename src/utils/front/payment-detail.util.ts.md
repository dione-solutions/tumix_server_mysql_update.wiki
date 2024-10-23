# SQL Query Migration Report for MySQL 8.0

## Overview

The transition from MySQL 5.7 to 8.0 introduces several changes that can affect existing SQL queries. This report identifies the failing SQL queries in the provided TypeScript code and offers solutions to update them for compatibility with MySQL 8.0.

### Common Issues in MySQL 8.0

1. **Reserved Keywords**: Certain keywords that were previously valid as identifiers may now conflict with reserved keywords.
2. **Variable Declaration**: The syntax for user-defined variables has changed.
3. **Join Syntax**: More stringent validation for JOIN clauses.
4. **GROUP_CONCAT and NULL Handling**: Changes in handling of NULL values in aggregation functions.

### Queries Identified for Update

#### 1. **Select My Office**
**Query:**
```sql
SELECT
    office_no,
    corporate_capacity,
    corporate_capacity_position,
    corporation_name,
    office_name,
    postal_no,
    prefecture_no,
    address_1,
    address_2,
    address_3,
    address_4,
    tel,
    fax,
    payment_memo
FROM
    office
WHERE
    office_no = $officeNo
    AND
    deletedAt IS NULL
```
**Issue**: The use of the `$officeNo` variable may lead to confusion or conflicts with MySQL's variable handling.

**Update**:
Replace `$officeNo` with `:officeNo` for named parameter binding.
```sql
WHERE office_no = :officeNo AND deletedAt IS NULL
```

**Example:**
```ts
sequelize.query(sql, {
    type: QueryTypes.SELECT,
    bind: {
        officeNo: officeNo
    }
})
```

---

#### 2. **Select Supplier Office**
**Query:**
```sql
WHERE
    s.supplier_no = $supplier_no
```
**Issue**: Similar to the previous issue, using `$supplier_no` could lead to confusion.

**Update**:
Change to `:supplier_no`.
```sql
WHERE s.supplier_no = :supplier_no
```

---

#### 3. **Select Payment List**
**Query:**
```sql
LEFT OUTER JOIN shipping_contract AS sc ON sc.shipping_contract_no = cp.shipping_contract_no AND sc.deletedAt IS NULL
```
**Issue**: The join condition may fail if `deletedAt` is NULL due to stricter checks in MySQL 8.0.

**Update**:
Ensure that the `deletedAt` check is explicitly handled.
```sql
LEFT OUTER JOIN shipping_contract AS sc ON sc.shipping_contract_no = cp.shipping_contract_no AND (sc.deletedAt IS NULL OR sc.deletedAt > NOW())
```

---

#### 4. **Load Address All**
**Query:**
```sql
GROUP_CONCAT(ifnull(pm.prefecture_name, '') order by clp.load_sort_no SEPARATOR '、')
```
**Issue**: MySQL 8.0 has stricter rules regarding the use of `ORDER BY` in aggregate functions.

**Update**:
Use a subquery to handle ordering before concatenation.
```sql
GROUP_CONCAT(pm.prefecture_name ORDER BY clp.load_sort_no SEPARATOR '、')
```

---

#### 5. **Select Driver and Truck Number**
**Query:**
```sql
LEFT JOIN (
    SELECT c.timeline_no, c.shipping_contract_no, c.chip_pair 
    FROM chip c 
    WHERE c.chip_type IN (${CHIP_TYPE.OTHER_CARGO_CHIP}, ${CHIP_TYPE.OTHER_CUT_SHIPPING_LOAD_CHIP})
    AND c.chip_area = ${CHIP_AREA.TIMELINE} 
    AND c.chip_status = ${CHIP_STATUS.NORMAL} 
    AND c.deletedAt is null
) c ON c.timeline_no = t.timeline_no
```
**Issue**: Use of inline variables for chip types can lead to SQL injection vulnerabilities.

**Update**:
Use parameterized queries instead of inline variable substitution.
```sql
LEFT JOIN (
    SELECT c.timeline_no, c.shipping_contract_no, c.chip_pair 
    FROM chip c 
    WHERE c.chip_type IN (:otherCargoChip, :otherCutShippingLoadChip)
    AND c.chip_area = :timelineArea 
    AND c.chip_status = :normalStatus 
    AND c.deletedAt IS NULL
) c ON c.timeline_no = t.timeline_no
```

---

### Conclusion

The migration from MySQL 5.7 to 8.0 requires careful attention to detail in SQL query syntax, especially regarding variable handling, aggregation functions, and join conditions. The updates suggested in this report will help ensure that the provided TypeScript code is compatible with MySQL 8.0 and adheres to best practices for database queries. 

Further testing should be performed in a development environment to validate these changes before deploying to production.