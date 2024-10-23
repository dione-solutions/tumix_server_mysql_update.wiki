# SQL Query Compatibility Report for Migration from MySQL 5.7 to 8.0

The following report outlines the issues identified in the TypeScript code after upgrading the SQL database from version 5.7 to 8.0. Each section includes a description of the problem, a mocked example, and recommendations for updating the queries to ensure compatibility with the new database version.

## Problem Summary

1. **Use of `ifnull()` and `now()` in Queries**
   - **Description**: MySQL 8.0 introduced stricter handling of NULL values and date functions.
   - **Example**:
     ```sql
     ifnull(a.contract_tel,o.tel ) as contract_tel
     ```
   - **Recommendation**: Use `COALESCE()` instead of `IFNULL()` as it is more standardized SQL.
     ```sql
     COALESCE(a.contract_tel, o.tel) as contract_tel
     ```

2. **Changes in Date Functions**
   - **Description**: The behavior of `NOW()`, `CURRENT_TIMESTAMP`, and similar functions may have changed slightly in 8.0.
   - **Example**:
     ```sql
     (c.deletedAt > now() or c.deletedAt is null)
     ```
   - **Recommendation**: Consider using `CURRENT_TIMESTAMP` for clearer semantics.
     ```sql
     (c.deletedAt > CURRENT_TIMESTAMP or c.deletedAt is null)
     ```

3. **String Comparison with NULL**
   - **Description**: MySQL 8.0 is stricter about comparisons between strings and NULL values.
   - **Example**:
     ```sql
     if (values["item_name"] && updateValues["item_name"] != "") {
     ```
   - **Recommendation**: Ensure to explicitly handle NULLs.
     ```sql
     if (values["item_name"] && updateValues["item_name"] && updateValues["item_name"] !== "") {
     ```

4. **Use of `GROUP_CONCAT` with DISTINCT**
   - **Description**: The `GROUP_CONCAT` function behavior may change when used with DISTINCT in 8.0.
   - **Example**:
     ```sql
     group_concat(distinct(csw.sec_work_no)) as sec_work_no
     ```
   - **Recommendation**: Ensure that the input data is correctly indexed and consider using subqueries if necessary.
     ```sql
     SELECT GROUP_CONCAT(DISTINCT csw.sec_work_no) as sec_work_no FROM ...
     ```

5. **Handling of JSON Data Types**
   - **Description**: MySQL 8.0 has improved support for JSON data types and functions.
   - **Example**: If using JSON data types, ensure to utilize the new JSON functions.
   - **Recommendation**: Use `JSON_EXTRACT()` and other JSON functions instead of older string parsing methods.

6. **String Functions and Regular Expressions**
   - **Description**: Changes in string handling and regular expression functions may affect existing queries.
   - **Example**:
     ```sql
     REGEXP
     ```
   - **Recommendation**: Review the use of regular expressions and test them in the new environment.

7. **Transaction Handling in Queries**
   - **Description**: Ensure that transactions are correctly handled, especially with the introduction of new isolation levels.
   - **Example**:
     ```ts
     sequelize.query(sql, { transaction: t })
     ```
   - **Recommendation**: Review transaction scopes and ensure they align with the new behavior in MySQL 8.0.

## Mocked Example of Query Update

### Original Query
```sql
SELECT 
  c.cargo_no,
  ifnull(a.contract_tel, o.tel) as contract_tel,
  (c.deletedAt > NOW() OR c.deletedAt IS NULL)
FROM 
  cargo c
LEFT JOIN 
  agreement a ON c.cargo_no = a.cargo_no
LEFT JOIN 
  office o ON a.office_no = o.office_no
WHERE 
  a.deletedAt IS NULL;
```

### Updated Query for MySQL 8.0
```sql
SELECT 
  c.cargo_no,
  COALESCE(a.contract_tel, o.tel) as contract_tel,
  (c.deletedAt > CURRENT_TIMESTAMP OR c.deletedAt IS NULL)
FROM 
  cargo c
LEFT JOIN 
  agreement a ON c.cargo_no = a.cargo_no
LEFT JOIN 
  office o ON a.office_no = o.office_no
WHERE 
  a.deletedAt IS NULL;
```

## Conclusion

The transition from MySQL version 5.7 to 8.0 requires careful attention to various changes in SQL syntax and behavior. By addressing the highlighted issues in the SQL queries, the application can ensure compatibility and improved performance in the new database environment. Each query should be thoroughly tested after making the recommended updates to confirm that they behave as expected.