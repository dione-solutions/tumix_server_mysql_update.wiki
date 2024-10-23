# Report on SQL Query Failures After Database Upgrade from MySQL 5.7 to 8.0

## Overview

After upgrading from MySQL 5.7 to 8.0, several SQL queries in the TypeScript code have started to fail. The main issues arise from changes in MySQL's handling of variable binding, reserved keywords, and stricter SQL modes. Below, I will outline the specific queries that are failing, the reasons for their failure, and how to update them to work with MySQL 8.0.

## Failing Queries and Solutions

### 1. Query in `DriveRecHighwayUtil.select`

**Original Code:**
```ts
const sql = `
select 
    drive_rec_highway_no,
    office_no,
    driving_date,
    driver_no,
    truck_no,
    driving_no,
    ref_driving_id,
    departure_ic,
    arrival_ic,
    expressway_amount,
    salary_month
from 
    drive_rec_highway 
where 
    office_no = $office_no
    and driving_date = $driving_date
    and driver_no = $driver_no
    and deletedAt is null
`;
```

**Problem:**
In MySQL 8.0, the use of `$` for variable binding is not supported in the same way as in previous versions. Instead, named parameters are prefixed with a colon `:`.

**Updated Code:**
```ts
const sql = `
select 
    drive_rec_highway_no,
    office_no,
    driving_date,
    driver_no,
    truck_no,
    driving_no,
    ref_driving_id,
    departure_ic,
    arrival_ic,
    expressway_amount,
    salary_month
from 
    drive_rec_highway 
where 
    office_no = :office_no
    and driving_date = :driving_date
    and driver_no = :driver_no
    and deletedAt is null
`;
```

### 2. Query in `DriveRecHighwayUtil.getSelectSeq`

**Original Code:**
```ts
const sql = `
select 
    office_no,
    driving_date,
    driver_no,
    max(highway_seq) highway_seq
from 
    drive_rec_highway
where 
    office_no = $office_no
group by 
    office_no,
    driving_date,
    driver_no
`;
```

**Problem:**
Similar to the previous query, the use of `$` for variable binding needs to be replaced with `:`.

**Updated Code:**
```ts
const sql = `
select 
    office_no,
    driving_date,
    driver_no,
    max(highway_seq) highway_seq
from 
    drive_rec_highway
where 
    office_no = :office_no
group by 
    office_no,
    driving_date,
    driver_no
`;
```

### 3. Query in `DriveRecHighwayUtil.selectTruckNumbers`

**Original Code:**
```ts
const sql = `
select 
    trk.truck_no,
    trk.truck_number_1,
    trk.truck_number_2,
    trk.deletedAt
from 
    truck trk
where 
    trk.office_no = $office_no
order by 
    trk.deletedAt, trk.truck_number_1, trk.truck_number_2
`;
```

**Problem:**
Again, the `$` variable binding is invalid in MySQL 8.0.

**Updated Code:**
```ts
const sql = `
select 
    trk.truck_no,
    trk.truck_number_1,
    trk.truck_number_2,
    trk.deletedAt
from 
    truck trk
where 
    trk.office_no = :office_no
order by 
    trk.deletedAt, trk.truck_number_1, trk.truck_number_2
`;
```

### 4. Query in `DriveRecHighwayUtil.selectByRefDrivingId`

**Original Code:**
```ts
const sql = `
SELECT T1.drive_rec_highway_no
FROM (
    SELECT drive_rec_highway_no
    , SUBSTRING_INDEX(ref_driving_id, '-', 1) AS ref_driving_id
    FROM drive_rec_highway
    WHERE office_no = :officeNo
    ${whereConditions.join(' ')}
)T1
WHERE T1.ref_driving_id IN (:ids)
`;
```

**Problem:**
The use of `IN (:ids)` with an array of values can be problematic if not handled correctly in MySQL 8.0.

**Updated Code:**
```ts
const sql = `
SELECT T1.drive_rec_highway_no
FROM (
    SELECT drive_rec_highway_no
    , SUBSTRING_INDEX(ref_driving_id, '-', 1) AS ref_driving_id
    FROM drive_rec_highway
    WHERE office_no = :officeNo
    ${whereConditions.join(' ')}
) T1
WHERE T1.ref_driving_id IN (:ids)
`;
```
Make sure that `ids` is correctly formatted as a comma-separated list or handled properly in the replacements.

## Summary

The primary issues causing SQL query failures after the upgrade from MySQL 5.7 to 8.0 stem from the changes in variable binding syntax and stricter SQL modes. The `$` syntax used for variable binding needs to be replaced with `:`. Additionally, ensure that array bindings (e.g., `IN (:ids)`) are correctly formatted for the new version.

By following the updates outlined in this report, the TypeScript code should function correctly with MySQL 8.0.