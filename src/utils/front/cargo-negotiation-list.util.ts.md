# SQL Queries Update Report

## Overview
This report identifies SQL queries in the provided TypeScript code that may fail due to changes in MySQL from version 5.7 to 8.0. The changes in MySQL 8.0 include stricter SQL modes, improvements in handling of NULLs, reserved keywords, and changes in the way certain functions behave. 

### Identified Issues and Solutions

---

### 1. **Use of `NOW()` with NULL Checks**
**Affected Queries:**
Multiple queries in the code use `NOW()` with checks against deleted records, e.g.:
```sql
AND (clpFr.deletedAt > NOW() OR clpFr.deletedAt IS NULL)
```

**Problem:**
In MySQL 8.0, the behavior of the `NOW()` function can lead to inconsistencies when used in conjunction with NULL checks. The condition could potentially misbehave in certain SQL modes.

**Solution:**
Use `COALESCE()` to provide a fallback value instead of relying on NULL checks. 

**Updated Query Example:**
```sql
AND COALESCE(clpFr.deletedAt, '9999-12-31') > NOW()
```

---

### 2. **Implicit Type Conversion**
**Affected Queries:**
Queries that perform implicit type conversion may fail. For example:
```sql
WHERE setting_key = "NEGOTIATIONS_LIST_LIMIT_DAYS"
```

**Problem:**
MySQL 8.0 has stricter type handling and may throw errors when trying to compare different types without explicit casting.

**Solution:**
Use explicit type casting to match data types properly.

**Updated Query Example:**
```sql
WHERE setting_key = CAST("NEGOTIATIONS_LIST_LIMIT_DAYS" AS CHAR)
```

---

### 3. **Use of `IFNULL()`**
**Affected Queries:**
Functions like `IFNULL()` are used in several places:
```sql
CASE WHEN (NOW() BETWEEN q.open_datetime AND q.close_datetime)
    THEN IFNULL(q.priority_fare_amount, 0) + IFNULL(q.priority_charge_amount, 0)
END
```

**Problem:**
While `IFNULL()` is still supported, its performance can be impacted when used in complex queries, especially under new optimizations in MySQL 8.0.

**Solution:**
Consider using `COALESCE()` instead, which is ANSI SQL compliant and performs better in some cases.

**Updated Query Example:**
```sql
CASE WHEN (NOW() BETWEEN q.open_datetime AND q.close_datetime)
    THEN COALESCE(q.priority_fare_amount, 0) + COALESCE(q.priority_charge_amount, 0)
END
```

---

### 4. **Reserved Keywords**
**Affected Queries:**
Certain keywords may now be reserved in MySQL 8.0. For instance, the use of `user`, `group`, etc., can lead to syntax errors.

**Problem:**
Using reserved words without backticks can result in SQL errors.

**Solution:**
Wrap reserved keywords in backticks.

**Updated Query Example:**
```sql
JOIN `user` u ON u.user_no = sc.user_no
```

---

### 5. **Use of `LIMIT` with Named Parameters**
**Affected Queries:**
The following segment uses named parameters for `LIMIT`:
```sql
LIMIT :offset, :limit
```

**Problem:**
Named parameters for `LIMIT` might not be supported correctly in MySQL 8.0.

**Solution:**
Use positional parameters instead.

**Updated Query Example:**
```sql
LIMIT ?, ?
```
And adjust the binding accordingly:
```ts
let bind = {
    office_no: officeNo,
    user_no: userNo,
    team_no: cond.team_no,
    offset: cond.offset,
    limit: cond.limit,
};
```

---

### Conclusion
The identified SQL queries may fail after upgrading to MySQL 8.0 due to stricter rules and behaviors. The proposed updates should ensure compatibility with the new version. Each update has been illustrated with examples to facilitate quick implementation. Testing should be conducted post-update to confirm that all queries execute as expected.