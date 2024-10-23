# Report on SQL Query Failures after Database Update from MySQL 5.7 to 8.0

## Overview
This report identifies SQL queries in the provided TypeScript code that may fail due to changes in MySQL from version 5.7 to 8.0. The updates in MySQL 8.0 include stricter SQL modes, improvements in handling NULL values, and changes in the handling of certain SQL syntax and features.

## Identified Issues

### 1. Use of `deletedAt` in JOIN Conditions
**Problem Description:**
In MySQL 8.0, the treatment of NULL values in comparisons can lead to unexpected results when using columns that might contain NULL. The queries frequently check for `deletedAt IS NULL`, which may cause issues if the handling of NULLs has changed.

**Example of Failing Query:**
```sql
LEFT JOIN hr_modification_history AS hmh
ON hmh.office_no = d.office_no AND hmh.driver_no = d.driver_no AND hmh.deletedAt IS NULL
```

**Proposed Fix:**
Instead of checking for NULL directly in the JOIN condition, consider filtering out records with NULL values in the WHERE clause after the JOIN. This ensures that the JOIN operation is not affected by NULLs.

**Updated Query:**
```sql
LEFT JOIN hr_modification_history AS hmh
ON hmh.office_no = d.office_no AND hmh.driver_no = d.driver_no
WHERE hmh.deletedAt IS NULL
```

### 2. Use of String Comparisons with NULL
**Problem Description:**
The SQL queries in the code use string comparisons and conditions that may inadvertently include NULL values, especially in WHERE clauses.

**Example of Failing Query:**
```sql
WHERE d.office_no = :office_no
${whereConditions.join(' ')}
```
If any of the `whereConditions` include NULL checks, this may lead to unexpected results.

**Proposed Fix:**
Ensure that all conditions explicitly handle NULL values. This can be achieved by rewriting conditions to account for NULLs.

**Updated Query:**
```sql
WHERE d.office_no = :office_no
AND (d.labor_regulations_no IS NULL OR d.labor_regulations_no IN (:labor_regulations_nos))
${whereConditions.join(' ')}
```

### 3. Use of `GROUP BY` with Non-Aggregated Columns
**Problem Description:**
MySQL 8.0 enforces stricter rules on `GROUP BY` clauses. All selected columns must either be aggregated or included in the `GROUP BY` clause.

**Example of Failing Query:**
```sql
GROUP BY d.driver_no, d.sei, d.mei, d.deletedAt, hmh.driving_date
```

**Proposed Fix:**
Ensure that all selected columns are included in the `GROUP BY` clause or are aggregated.

**Updated Query:**
```sql
GROUP BY d.driver_no, d.sei, d.mei, d.deletedAt, hmh.driving_date
HAVING COUNT(hmh.driving_date) > 0
```

### 4. Handling of Date Functions
**Problem Description:**
The way dates are handled may differ between MySQL versions. The use of `BETWEEN` with date conversions must be verified to ensure correctness.

**Example of Failing Query:**
```sql
AND hmh.driving_date BETWEEN :date_from AND :date_to
```

**Proposed Fix:**
Ensure that the date columns are in the correct format and consider using explicit date functions if necessary.

**Updated Query:**
```sql
AND hmh.driving_date >= :date_from AND hmh.driving_date <= :date_to
```

## Conclusion
The transition from MySQL 5.7 to 8.0 can introduce several challenges, particularly around NULL handling, stricter SQL modes, and changes in aggregation behavior. The proposed fixes should allow the queries to execute successfully under the new version of the database. It is advisable to test each query thoroughly after applying these changes to ensure they produce the expected results.