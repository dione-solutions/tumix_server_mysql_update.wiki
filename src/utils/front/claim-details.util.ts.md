# SQL Query Update Report for Migration from MySQL 5.7 to 8.0

## Overview
The code provided interacts with a MySQL database using Sequelize ORM. Following the upgrade from MySQL 5.7 to 8.0, several queries may encounter issues due to changes in SQL syntax and behavior. This report details the identified problems and their solutions for each failing query.

---

## 1. **Query: `selectMyOffice`**
### Problem
The query uses positional parameters `$officeNo` which is not supported in MySQL 8.0. Instead, named parameters should be used.

### Example
**Old Query:**
```sql
WHERE office_no = $officeNo AND deletedAt IS NULL
```

**Updated Query:**
```sql
WHERE office_no = :officeNo AND deletedAt IS NULL
```

### Explanation
Change `$officeNo` to `:officeNo` to use named parameters, which is the recommended approach in Sequelize.

---

## 2. **Query: `selectClaimOffice`**
### Problem
Similar to the previous query, this query uses `$office_no` and `$requst_supplier_no` as positional parameters which will fail in MySQL 8.0.

### Example
**Old Query:**
```sql
WHERE s.supplier_no = $requst_supplier_no
```

**Updated Query:**
```sql
WHERE s.supplier_no = :requst_supplier_no
```

### Explanation
Change `$requst_supplier_no` to `:requst_supplier_no` to conform to the named parameter syntax.

---

## 3. **Query: `getTaxRate`**
### Problem
The query uses `$targetDate` as a positional parameter. Additionally, the handling of date formats might need adjustments as MySQL 8.0 introduces stricter date validation.

### Example
**Old Query:**
```sql
AND start_date < $targetDate AND end_date > $targetDate
```

**Updated Query:**
```sql
AND start_date < :targetDate AND end_date > :targetDate
```

### Explanation
Change `$targetDate` to `:targetDate` to ensure compliance with named parameters.

---

## 4. **Query: `getChipInfo`**
### Problem
The query also uses `$shippingContractNo`, and similar to the previous examples, this should be replaced with a named parameter.

### Example
**Old Query:**
```sql
AND c.shipping_contract_no = $shippingContractNo
```

**Updated Query:**
```sql
AND c.shipping_contract_no = :shippingContractNo
```

### Explanation
Update `$shippingContractNo` to `:shippingContractNo` for consistent parameter usage.

---

## 5. **Query: `selectBillingSupplierFollowerNos`**
### Problem
The query uses `$supplierNo`, which is again a positional parameter and needs conversion.

### Example
**Old Query:**
```sql
WHERE (s.billing_supplier_no = $supplierNo OR s.supplier_no = $supplierNo)
```

**Updated Query:**
```sql
WHERE (s.billing_supplier_no = :supplierNo OR s.supplier_no = :supplierNo)
```

### Explanation
Change `$supplierNo` to `:supplierNo` for named parameter compliance.

---

## 6. **Query: `selectClaimTruckNumber`**
### Problem
The query uses `$shipping_contract_no` as a positional parameter.

### Example
**Old Query:**
```sql
WHERE sc1.shipping_contract_no = $shipping_contract_no
```

**Updated Query:**
```sql
WHERE sc1.shipping_contract_no = :shipping_contract_no
```

### Explanation
Update `$shipping_contract_no` to `:shipping_contract_no` to utilize named parameters.

---

## 7. **Handling of Group By and Order By**
### Problem
MySQL 8.0 has stricter requirements for `GROUP BY` and `ORDER BY` clauses. Ensure all selected columns that are not aggregated are included in the `GROUP BY` clause.

### Example
**Old Query:**
```sql
GROUP BY c.cargo_no
```

**Updated Query:**
Make sure all non-aggregated fields included in the `SELECT` clause are also present in the `GROUP BY` clause.

### Explanation
This change is necessary to comply with SQL mode `ONLY_FULL_GROUP_BY`, which is enabled by default in MySQL 8.0.

---

## Summary
The transition from MySQL 5.7 to 8.0 requires updates to SQL queries to ensure they comply with the new syntax and stricter rules. The key changes involve switching from positional to named parameters and ensuring proper handling of `GROUP BY` and `ORDER BY` clauses. Following these updates will ensure the code functions correctly with the updated database version.