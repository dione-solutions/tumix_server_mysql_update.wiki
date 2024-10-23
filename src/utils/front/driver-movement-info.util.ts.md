# SQL Query Upgrade Report for MySQL 8.0

## Overview

The code provided attempts to execute SQL queries using Sequelize ORM against a MySQL database. After upgrading from MySQL version 5.7 to version 8.0, some SQL queries may fail due to changes in syntax, reserved keywords, and default behaviors. This report identifies the issues in the SQL queries and provides solutions to fix them.

## Identified Issues

### 1. Use of `$variable` Syntax

#### Problem Description

In MySQL 8.0, the use of `$variable` syntax for binding parameters is not supported. Instead, the `:variable` syntax should be used.

#### Example from Code

```sql
AND d.office_no = $office_no
```

#### Updated Query

```sql
AND d.office_no = :office_no
```

### 2. `IFNULL` and `CONCAT` Usage with LIKE

#### Problem Description

Using `IFNULL` and `CONCAT` in the `LIKE` condition may not return expected results due to stricter SQL mode settings in MySQL 8.0. 

#### Example from Code

```sql
AND CONCAT(IFNULL(d.sei,''), IFNULL(d.mei,'')) LIKE '%` + cond.driver_name + `%'
```

#### Updated Query

```sql
AND CONCAT(d.sei, d.mei) LIKE CONCAT('%', :driver_name, '%')
```

### 3. Using `CAST` on Dates

#### Problem Description

MySQL 8.0 has enhanced date handling, and the use of `CAST` may not be necessary. Direct comparisons can be performed on date fields.

#### Example from Code

```sql
AND CAST(dr.start_datetime AS DATE) >= CAST($from_date AS DATE)
```

#### Updated Query

```sql
AND dr.start_datetime >= :from_date
```

### 4. Use of `now()`

#### Problem Description

In MySQL 8.0, the use of `now()` might return a timestamp that does not match the expected format. It is better to use `CURRENT_TIMESTAMP` instead.

#### Example from Code

```sql
AND (wt.deletedAt > now() OR wt.deletedAt IS NULL)
```

#### Updated Query

```sql
AND (wt.deletedAt > CURRENT_TIMESTAMP OR wt.deletedAt IS NULL)
```

## Complete Updated Queries

### Updated `selectDriverResultInfo` Method

```ts
let sql = `
  SELECT
    d.sei AS sei,
    d.sei_kana AS sei_kana,
    d.mei AS mei,
    d.mei_kana AS mei_kana,
    wt.working_time_no AS working_time_no,
    DATE_FORMAT(dr.start_datetime,'%Y/%m/%d') as start_date,
    DATE_FORMAT(dr.start_datetime,'%H:%i:%S') as start_time,
    DATE_FORMAT(dr.handle_start_datetime,'%Y/%m/%d') as handle_start_date,
    DATE_FORMAT(dr.handle_start_datetime,'%H:%i:%S') as handle_start_time,
    DATE_FORMAT(dr.handle_end_datetime,'%Y/%m/%d') as handle_end_date,
    DATE_FORMAT(dr.handle_end_datetime,'%H:%i:%S') as handle_end_time,
    DATE_FORMAT(dr.leaves_datetime,'%Y/%m/%d') as leaves_date,
    DATE_FORMAT(dr.leaves_datetime,'%H:%i:%S') as leaves_time
  FROM driver AS d
  INNER JOIN working_time AS wt ON d.driver_no = wt.driver_no
  WHERE ( wt.deletedAt > CURRENT_TIMESTAMP OR wt.deletedAt IS NULL )
  AND d.office_no = :office_no
  ${cond.driver_name ? `AND CONCAT(d.sei, d.mei) LIKE CONCAT('%', :driver_name, '%')` : ''}
  INNER JOIN driver_result AS dr ON wt.working_time_no = dr.working_time_no
  INNER JOIN office o ON d.office_no = o.office_no
  WHERE ( dr.deletedAt > CURRENT_TIMESTAMP OR dr.deletedAt IS NULL )
  AND dr.start_datetime >= :from_date
  AND dr.start_datetime <= :to_date
  ORDER BY d.sei_kana ASC, d.mei_kana ASC, d.driver_no ASC, wt.work_start_time
`;
```

### Updated `selectAttendanceAdvance` Method

```ts
let sql = `
  SELECT DISTINCT
    wt.working_time_no,
    di.driving_info_type,
    di.sec_work_no,
    swm.sec_work_name,
    di.driving_info_no,
    di.start_datetime,
    DATE_FORMAT(di.start_datetime,'%Y/%m/%d') as start_date,
    DATE_FORMAT(di.start_datetime,'%H:%i:%S') as start_time,
    DATE_FORMAT(di.end_datetime,'%Y/%m/%d') as end_date,
    DATE_FORMAT(di.end_datetime,'%H:%i:%S') as end_time,
    t.truck_number_1,
    t.truck_number_2,
    t.truck_name,
    ttm.truck_type_name,
    tmm.truck_model_name,
    clp.place_name,
    clp.load_place_type,
    clp.prefecture_no,
    clp.address_1,
    clp.address_2,
    clp.address_3,
    clp.address_4,
    ( CASE WHEN o.corporation_name IS NOT NULL THEN o.corporation_name
      WHEN s.corporation_name IS NOT NULL THEN s.corporation_name
      WHEN so.corporation_name IS NOT NULL THEN so.corporation_name END ) AS supplier_corporation_name,
    c.item_name
  FROM
    working_time AS wt
  INNER JOIN driving_info AS di ON di.working_time_no = wt.working_time_no
  AND ( di.deletedAt > CURRENT_TIMESTAMP OR di.deletedAt IS NULL )
  LEFT OUTER JOIN operation_order AS oo ON oo.cargo_load_place_no = di.cargo_load_place_no
  AND ( oo.deletedAt > CURRENT_TIMESTAMP OR oo.deletedAt IS NULL )
  LEFT OUTER JOIN truck AS t ON oo.truck_no = t.truck_no
  LEFT OUTER JOIN truck_type_master AS ttm ON t.truck_type_no = ttm.truck_type_no
  LEFT OUTER JOIN truck_model_master tmm ON t.truck_model_no = tmm.truck_model_no
  LEFT OUTER JOIN sec_work_master AS swm ON di.sec_work_no = swm.sec_work_no
  LEFT OUTER JOIN cargo_load_place AS clp ON di.cargo_load_place_no = clp.cargo_load_place_no
  LEFT OUTER JOIN cargo AS c ON clp.cargo_no = c.cargo_no
  LEFT OUTER JOIN (
    SELECT shipping_request_no, created_cargo_no AS cargo_no FROM shipping_contract WHERE created_cargo_no IS NOT NULL AND office_no = :office_no AND :from_date <= start_datetime AND start_datetime < :to_date
    UNION ALL
    SELECT shipping_request_no, self_cargo_no AS cargo_no FROM shipping_contract WHERE created_cargo_no IS NULL AND office_no = :office_no AND :from_date <= start_datetime AND start_datetime < :to_date
  ) sc ON sc.cargo_no = c.cargo_no
  LEFT OUTER JOIN shipping_request AS sr ON sc.shipping_request_no = sr.shipping_request_no
  LEFT OUTER JOIN supplier AS s ON s.supplier_no = sr.request_supplier_no
  LEFT OUTER JOIN office AS o ON s.supplier_office_no = o.office_no
  LEFT OUTER JOIN shipping_contract AS scs ON scs.sales_cargo_no = c.cargo_no AND scs.self_cargo_no IS NULL
  LEFT OUTER JOIN office AS so ON scs.office_no = so.office_no
  WHERE wt.working_time_no = :d_working_time_no
  AND ( wt.deletedAt > CURRENT_TIMESTAMP OR wt.deletedAt IS NULL )
  ORDER BY di.driving_info_no
`;
```

## Conclusion

This report identifies critical changes necessary to adapt existing SQL queries to be compatible with MySQL 8.0. By implementing these updates, the application should work seamlessly with the new database version.