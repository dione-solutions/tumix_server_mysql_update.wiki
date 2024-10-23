# SQL Query Update Report for Migration from MySQL 5.7 to 8.0

## Overview

The code provided contains several SQL queries that were originally designed to work with MySQL 5.7. After upgrading to MySQL 8.0, certain queries may fail due to changes in SQL syntax, reserved keywords, or behavior of certain functions. This report identifies the problematic queries and provides solutions to update them for compatibility with MySQL 8.0.

### 1. Query: `selectMyOfficeInfo`

```ts
const sql = `
    SELECT
        truck_view_flag,
        corporation_name,
        office_name,
        corporate_capacity,
        corporate_capacity_position
    FROM office
    WHERE
        office_no = $office_no
        AND
        deletedAt IS NULL
    LIMIT 1
`;
```

#### Problem Description
In MySQL 8.0, the default SQL mode includes `STRICT_TRANS_TABLES`, which may cause issues if `deletedAt` is not nullable and the query tries to return rows that do not meet this condition.

#### Solution
Ensure that the `deletedAt` field is nullable or modify the query to handle cases where it might not be.

#### Mocked Example
If `deletedAt` is not nullable, update the logic:
```sql
WHERE
    office_no = $office_no
    AND
    (deletedAt IS NULL OR deletedAt > NOW())
```

---

### 2. Query: `selectDispatchDailyTimelineInfo`

```ts
sql += `
    INNER JOIN filter_info AS fi ON fi.custom_filter_no = $filter_no AND fi.driver_no = tl.driver_no AND fi.deletedAt IS NULL
`;
```

#### Problem Description
In MySQL 8.0, the use of certain implicit joins and conditions might lead to ambiguous results or errors if the `deletedAt` column is not handled correctly.

#### Solution
Make sure to explicitly check the `deletedAt` field in the `WHERE` clause.

#### Mocked Example
Update the join condition to include `deletedAt` checks:
```sql
INNER JOIN filter_info AS fi ON fi.custom_filter_no = $filter_no 
    AND fi.driver_no = tl.driver_no 
    AND (fi.deletedAt IS NULL OR fi.deletedAt > NOW())
```

---

### 3. Query: `selectDispatchDailyChipInfo`

```ts
sql = `
    LEFT OUTER JOIN cargo_load_place load_cglp ON load_cglp.cargo_no = cg.cargo_no AND load_cglp.cargo_load_place_no = (
        SELECT
            clpMIN.cargo_load_place_no
        FROM
            cargo_load_place clpMIN
        WHERE
            clpMIN.cargo_no = cg.cargo_no
            AND clpMIN.load_place_type = 1
            AND (clpMIN.deletedAt > now() OR clpMIN.deletedAt IS NULL)
            AND
            CASE
                WHEN cp.chip_type IN (14, 16) THEN clpMIN.base_flag = 1
                ELSE clpMIN.base_flag = 0
            END
        ORDER BY
            clpMIN.load_sort_no ASC
        LIMIT 1
    )
`;
```

#### Problem Description
In MySQL 8.0, using `NOW()` in subqueries can lead to inconsistencies if the outer query's execution time differs from the inner query's. 

#### Solution
Replace `NOW()` with a specific timestamp or use a `JOIN` instead of a subquery to avoid the issue.

#### Mocked Example
Update the subquery to use a variable or a fixed timestamp:
```sql
LEFT OUTER JOIN cargo_load_place load_cglp ON load_cglp.cargo_no = cg.cargo_no AND load_cglp.cargo_load_place_no = (
    SELECT
        clpMIN.cargo_load_place_no
    FROM
        cargo_load_place clpMIN
    WHERE
        clpMIN.cargo_no = cg.cargo_no
        AND clpMIN.load_place_type = 1
        AND (clpMIN.deletedAt IS NULL OR clpMIN.deletedAt > :current_timestamp)
        ...
)
```

---

### 4. Use of `IFNULL`

```sql
,IFNULL( ag.fare_amount, 0 ) + IFNULL( ag.charge_amount, 0 ) AS yosha_amount
```

#### Problem Description
While `IFNULL` is still supported in MySQL 8.0, it is recommended to use `COALESCE` instead for better performance and readability.

#### Solution
Replace `IFNULL` with `COALESCE`.

#### Mocked Example
Update the SQL to use `COALESCE`:
```sql
COALESCE( ag.fare_amount, 0 ) + COALESCE( ag.charge_amount, 0 ) AS yosha_amount
```

---

### Conclusion

These updates to the SQL queries will ensure compatibility with MySQL 8.0. It is important to thoroughly test all queries after making these changes to confirm that they perform as expected with the new database version. Additionally, consider reviewing other aspects of the application that may be affected by the database upgrade.