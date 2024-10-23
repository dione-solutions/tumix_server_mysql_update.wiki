# SQL Query Update Report for MySQL 8.0 Compatibility

## Overview
The code provided utilizes SQL queries that may not be compatible with MySQL 8.0 due to various changes in SQL syntax and behavior. This report identifies the segments of code that are likely to fail and provides recommendations for updating them.

## Identified Issues

### 1. Use of `IFNULL` Function
#### Problem
The `IFNULL` function is still supported in MySQL 8.0, but it's recommended to use `COALESCE` for better compatibility and readability. 

#### Query Segment
```sql
ifnull(o.corporation_name, s.corporation_name) as corporation_name,
```

#### Suggested Update
Replace `IFNULL` with `COALESCE`:
```sql
COALESCE(o.corporation_name, s.corporation_name) as corporation_name,
```

### 2. Use of `$` for Bind Variables
#### Problem
MySQL 8.0 does not support the `$` prefix for bind variables. Instead, named placeholders should be used with a `:` prefix.

#### Query Segment
```sql
WHERE s.office_no = $office_no 
AND (s.deletedAt > now() or s.deletedAt is null)
```

#### Suggested Update
Change the bind variable syntax from `$variable` to `:variable`:
```sql
WHERE s.office_no = :office_no 
AND (s.deletedAt > NOW() OR s.deletedAt IS NULL)
```

### 3. Handling of `deletedAt` Field
#### Problem
The logic checking for deleted records using `deletedAt > NOW()` may not align with the new behavior of NULL values in MySQL 8.0. It is advisable to explicitly check for NULL values first.

#### Query Segment
```sql
AND (s.deletedAt > now() or s.deletedAt is null)
```

#### Suggested Update
Update the condition to explicitly check for NULL before comparing with NOW:
```sql
AND (s.deletedAt IS NULL OR s.deletedAt > NOW())
```

### 4. Use of `LIMIT` with Named Placeholders
#### Problem
Similar to the bind variable issue, the syntax for the `LIMIT` clause needs to be updated to use named placeholders.

#### Query Segment
```sql
LIMIT $start_position, $count
```

#### Suggested Update
Change to:
```sql
LIMIT :start_position, :count
```

## Mocked Example of Updated Query
Here is how the updated SQL query would look after making the necessary changes:

```sql
let sql = `
SELECT 
  s.supplier_no,
  s.office_no,
  s.supplier_office_no,
  COALESCE(o.corporation_name, s.corporation_name) AS corporation_name,
  COALESCE(o.corporation_name_kana, s.corporation_name_kana) AS corporation_name_kana,
  COALESCE(o.office_name, s.office_name) AS office_name,
  COALESCE(o.office_name_kana, s.office_name_kana) AS office_name_kana,
  COALESCE(o.postal_no, s.postal_no) AS postal_no,
  COALESCE(o.prefecture_no, s.prefecture_no) AS prefecture_no,
  COALESCE(o.address_1, s.address_1) AS address_1,
  COALESCE(o.address_2, s.address_2) AS address_2,
  COALESCE(o.address_3, s.address_3) AS address_3,
  COALESCE(o.address_4, s.address_4) AS address_4,
  COALESCE(o.tel, s.tel) AS tel,
  COALESCE(o.tel_for_search, s.tel_for_search) AS tel_for_search,
  COALESCE(o.fax, s.fax) AS fax,
  COALESCE(o.fax_for_search, s.fax_for_search) AS fax_for_search,
  s.collective_output,
  s.payment_flag,
  s.base_date,
  s.close_date,
  s.payment_site,
  s.payment_site_days,
  s.deletedAt,
  s.created_user_no,
  s.createdAt,
  s.updated_user_no,
  s.updatedAt
FROM supplier s 
LEFT OUTER JOIN office o ON (s.supplier_office_no = o.office_no)
WHERE s.office_no = :office_no 
AND (s.deletedAt IS NULL OR s.deletedAt > NOW()) 
AND (o.deletedAt IS NULL OR o.deletedAt > NOW())
ORDER BY corporation_name_kana ASC, office_name_kana ASC
`

if (supplierNo) {
    sql += ` AND s.supplier_no = :supplier_no`;
}

sql += ` 
LIMIT :start_position, :count
`
```

## Conclusion
The SQL queries in the provided TypeScript code have several areas that need to be updated for compatibility with MySQL 8.0. The changes primarily involve using `COALESCE` instead of `IFNULL`, adjusting bind variable syntax from `$` to `:`, and refining the conditions for handling `deletedAt` fields. Implementing these updates will ensure that the application continues to function smoothly with the new database version.