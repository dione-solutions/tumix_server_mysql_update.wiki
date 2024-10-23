# Report on SQL Queries Failing After MySQL Upgrade from 5.7 to 8.0

The migration from MySQL 5.7 to 8.0 may cause certain SQL queries to fail due to changes in SQL syntax, reserved keywords, and stricter SQL mode settings. Below are the identified SQL queries in the provided TypeScript code that may be affected, along with mocked examples and recommendations for updates.

## 1. **Changes in Reserved Keywords**

### Problem:
MySQL 8.0 introduced new reserved keywords, and if any of the identifiers (like table or column names) in the SQL queries use these keywords, they will throw errors.

#### Example:
If a column name like `order` or `group` is used, it needs to be enclosed in backticks to avoid conflict with SQL reserved keywords.

### Update:
Change the column names in the SQL queries to include backticks. For example:

```sql
SELECT * FROM `orders` WHERE `group` = 'some_value';
```

## 2. **Default SQL Mode Changes**

### Problem:
MySQL 8.0 has stricter SQL modes by default, which may lead to queries failing if they rely on less strict behavior, such as allowing NULL in columns that are defined as NOT NULL.

### Mocked Example:
If a query attempts to insert a NULL value into a NOT NULL column, it will throw an error.

```ts
const values = {
    allowance_amount: null,  // Assuming allowance_amount is NOT NULL
};
```

### Update:
Ensure that all values being inserted into NOT NULL columns are validated to be non-null before the insert operation:

```ts
if (values.allowance_amount === null) {
    throw new ApplicationError('allowance_amount cannot be null');
}
```

## 3. **Removal of `GROUP BY` Implicit Behavior**

### Problem:
MySQL 8.0 requires that all columns in a `SELECT` statement that are not aggregated must be included in the `GROUP BY` clause. This might lead to queries that functioned previously to fail if they were relying on implicit grouping.

### Mocked Example:
If a query is written without explicitly including all selected fields in `GROUP BY`, it will fail.

```sql
SELECT driver_no, COUNT(*) FROM salary_allowance GROUP BY driver_no;  // Fails if other columns are selected without aggregation
```

### Update:
Ensure all selected fields are either aggregated or included in the `GROUP BY` clause:

```sql
SELECT driver_no, COUNT(*) FROM salary_allowance GROUP BY driver_no, office_no;  // Include all selected columns
```

## 4. **Handling JSON Data Types**

### Problem:
In MySQL 8.0, the handling of JSON data types has been improved, but older methods may not work as expected.

### Mocked Example:
If the following query was used to extract data from a JSON column, it might not work as intended:

```sql
SELECT JSON_UNQUOTE(JSON_EXTRACT(data, '$.field')) AS field FROM my_table;
```

### Update:
Ensure that you are using the correct JSON functions, and validate that the JSON data structure is compatible with the new version.

```sql
SELECT JSON_UNQUOTE(JSON_EXTRACT(data, '$.field')) AS field FROM my_table WHERE JSON_VALID(data);
```

## 5. **Changes in Default Character Sets and Collations**

### Problem:
MySQL 8.0 defaults to `utf8mb4` character set and may cause issues if the database or columns were previously set to a different character set.

### Mocked Example:
If a query is attempting to insert or compare strings that are of different character sets, it may fail.

### Update:
Ensure consistent character sets across your database, tables, and columns. You can specify the character set in your queries:

```sql
CREATE TABLE my_table (
    name VARCHAR(255) CHARACTER SET utf8mb4,
    ...
);
```

## Conclusion

After upgrading to MySQL 8.0, it is crucial to review all SQL queries for potential issues related to reserved keywords, default SQL modes, grouping behavior, JSON handling, and character set changes. The examples provided illustrate common problems and recommended solutions. Testing queries in a development environment before deploying to production is advisable to ensure compatibility with the new MySQL version.