# SQL Migration Report: Updating Queries for MySQL 8.0 Compatibility

## Overview
The migration from MySQL 5.7 to 8.0 introduces several changes that may cause queries to fail. This report identifies the SQL queries in the provided TypeScript code that are likely to encounter issues due to these changes and suggests modifications to ensure compatibility with MySQL 8.0.

### Key Changes in MySQL 8.0
1. **Reserved Words**: Some words that were not reserved in previous versions may be reserved in 8.0.
2. **Default SQL Mode**: The default SQL mode has changed, which can affect how queries are parsed and executed.
3. **Handling of NULLs**: The behavior of functions like `IFNULL()` and `COALESCE()` may differ.
4. **String Comparison**: Changes in collation settings can affect string comparisons.

## Identified Issues and Suggested Fixes

### 1. Query in `getDriverInfo`
```sql
SELECT
    d.driver_no AS driver_no
    , IFNULL(lr.variable_work_setting,0) AS variable_work_setting
FROM
    driver AS d
    LEFT JOIN labor_regulations AS lr
        ON lr.labor_regulations_no = d.labor_regulations_no
WHERE
    d.office_no = :officeNo
    AND d.driver_no IN ( :driverNos )
```
#### Problem
- The use of `IN (:driverNos)` may not accept an array directly in MySQL 8.0.

#### Suggested Fix
- Convert `driverNos` to a comma-separated string before using it in the query.

#### Mocked Example
```ts
const driverNosString = driverNos.join(',');
const sql = `
  ...
  AND d.driver_no IN (${driverNosString})
`;
```

### 2. Query in `getMilageForCompany`
```sql
SELECT
    SUM(t.milage) AS milage
FROM
    (
        SELECT
            drb.office_no
            , drb.driver_no
            , drt.milage
        FROM
            drive_rec_base AS drb
            INNER JOIN drive_rec_truck AS drt
                ON drt.driving_no = drb.driving_no
        WHERE
            drb.office_no = :officeNo
            AND drb.driver_no IN (:driverNos)
            AND ( drb.driving_date >= :dateFrom AND drb.driving_date <= :dateTo )
    ) AS t
GROUP BY t.office_no
```
#### Problem
- Similar to the previous issue, `IN (:driverNos)` may not work as intended.

#### Suggested Fix
- Convert `driverNos` to a string format.

#### Mocked Example
```ts
const driverNosString = driverNos.join(',');
const sql = `
  ...
  AND drb.driver_no IN (${driverNosString})
`;
```

### 3. Query in `getImprovementStandardsForCompany`
```sql
SELECT 
    ims.driver_no
    , ims.driving_date
    , ims.continuous_workdays
    , ims.binding_time_judge2
    , ims.rest_time_judge
    , ims.handle_avg_time_judge
    , o.continuous_handle_check
    , ims.continuous_handle_count_30min
    , ims.continuous_handle_count_whole
FROM
    improvement_standards AS ims
    INNER JOIN office AS o
        ON ims.office_no = o.office_no
WHERE
    ims.office_no = :officeNo
    AND ims.driver_no IN (:driverNos)
    AND  ( ims.driving_date >= :dateFrom AND ims.driving_date <= :dateTo )
```
#### Problem
- The `IN (:driverNos)` problem persists here as well.

#### Suggested Fix
- Convert `driverNos` to a string format.

#### Mocked Example
```ts
const driverNosString = driverNos.join(',');
const sql = `
  ...
  AND ims.driver_no IN (${driverNosString})
`;
```

## Conclusion
The primary issue identified in the SQL queries stems from the handling of array parameters in the `IN` clause. To ensure compatibility with MySQL 8.0, it is recommended to convert these arrays into a comma-separated string format before executing the queries. 

Implementing these changes should resolve the issues arising from the upgrade to MySQL 8.0. Further testing should be conducted to ensure that all functionality is preserved and that no new issues are introduced.