# SQL Migration Report: Issues and Fixes for MySQL 8.0 Upgrade

## Overview
The provided TypeScript code contains several SQL queries that were functioning correctly in MySQL 5.7 but have encountered issues after upgrading to MySQL 8.0. The changes in MySQL 8.0 include stricter SQL syntax requirements, changes in default SQL modes, and other optimizations that may affect existing queries.

### Identified Issues

1. **Use of `LIMIT` with Subqueries**
   - **Problem**: The use of `LIMIT` in subqueries without an `ORDER BY` clause may cause issues in MySQL 8.0 due to the stricter SQL mode settings.
   - **Affected Code Segment**:
     ```sql
     SELECT
         clpMIN.cargo_load_place_no 
     FROM
         cargo_load_place clpMIN 
     WHERE
         clpMIN.cargo_no = sc1.created_cargo_no 
         AND clpMIN.load_place_type = 1 
         AND clpMIN.deletedAt IS NULL 
     ORDER BY
         clpMIN.load_sort_no ASC 
     LIMIT
         1
     ```
   - **Fix**: Ensure that every subquery that uses `LIMIT` has a corresponding `ORDER BY` clause to maintain consistency.
   - **Updated Example**:
     ```sql
     SELECT
         clpMIN.cargo_load_place_no 
     FROM
         cargo_load_place clpMIN 
     WHERE
         clpMIN.cargo_no = sc1.created_cargo_no 
         AND clpMIN.load_place_type = 1 
         AND clpMIN.deletedAt IS NULL 
     ORDER BY
         clpMIN.load_sort_no ASC 
     LIMIT 1
     ```

2. **Use of `||` for Logical OR**
   - **Problem**: MySQL does not support `||` as a logical OR operator by default. Instead, it uses `OR`.
   - **Affected Code Segment**:
     ```sql
     where_deposit_flag = ` AND ( da.deposit_flag <> 1 || da.deposit_flag is null )`;
     ```
   - **Fix**: Replace `||` with `OR`.
   - **Updated Example**:
     ```sql
     where_deposit_flag = ` AND ( da.deposit_flag <> 1 OR da.deposit_flag is null )`;
     ```

3. **Use of `COALESCE` with Non-NULL Defaults**
   - **Problem**: In some cases, using `COALESCE` with non-null defaults can lead to unexpected results due to stricter evaluation of NULL values.
   - **Affected Code Segment**:
     ```sql
     COALESCE(bs.close_date, (CASE WHEN s.supplier_office_no IS NULL THEN s.close_date ...)
     ```
   - **Fix**: Ensure that the fallback values are also evaluated correctly.
   - **Updated Example**:
     ```sql
     COALESCE(bs.close_date, (CASE WHEN s.supplier_office_no IS NULL THEN s.close_date ELSE NULL END))
     ```

4. **String Comparison with `LIKE`**
   - **Problem**: The syntax used for string matching in the `LIKE` condition may need to consider character set and collation settings in MySQL 8.0.
   - **Affected Code Segment**:
     ```sql
     AND (bs.s_corporation_name LIKE $corporationName OR bs.o_corporation_name LIKE $corporationName)
     ```
   - **Fix**: Ensure that the character set and collation are appropriate for the comparison.
   - **Updated Example**:
     ```sql
     AND (bs.s_corporation_name COLLATE utf8_unicode_ci LIKE $corporationName OR bs.o_corporation_name COLLATE utf8_unicode_ci LIKE $corporationName)
     ```

5. **Implicit Data Type Conversions**
   - **Problem**: MySQL 8.0 has stricter data type handling, and implicit conversions may not work as they did in 5.7.
   - **Affected Code Segment**:
     ```sql
     CASE WHEN s.payment_site = $usePaymentSiteDays THEN s.payment_site_days ELSE s.payment_site END AS payment_site
     ```
   - **Fix**: Explicitly cast data types where necessary.
   - **Updated Example**:
     ```sql
     CASE WHEN CAST(s.payment_site AS UNSIGNED) = CAST($usePaymentSiteDays AS UNSIGNED) THEN s.payment_site_days ELSE s.payment_site END AS payment_site
     ```

6. Removal of `sql_mode=NO_ZERO_DATE`
    - **Problem**: The default SQL mode in MySQL 8.0 includes `STRICT_TRANS_TABLES`, which may cause issues when inserting invalid date values.
    - **Example**: Inserting a date like `0000-00-00` will raise an error in MySQL 8.0.

    - **Update**: Ensure that your code does not attempt to insert invalid date values. You can validate dates before inserting them into the database.

### Conclusion
The migration from MySQL 5.7 to 8.0 requires careful examination of SQL queries to ensure compatibility. The issues identified above are common pitfalls that may lead to failures in query execution. By applying the suggested changes, the SQL queries should function seamlessly in the new MySQL version. It is also recommended to run regression tests to ensure that the application behaves as expected after these changes.