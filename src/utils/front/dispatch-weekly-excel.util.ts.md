# SQL Query Migration Report for MySQL 8.0

## Overview

The transition from MySQL 5.7 to 8.0 has introduced several changes that may affect the existing SQL queries. This report outlines the failing segments of the TypeScript code and provides guidance on how to modify them for compatibility with MySQL 8.0.

### Key Changes in MySQL 8.0

1. **Removal of `IFNULL()`**: While `IFNULL()` is still supported, it is recommended to use `COALESCE()` for better standard compliance.
2. **Reserved Keywords**: Some identifiers may now be reserved keywords in MySQL 8.0.
3. **Default Authentication**: The default authentication plugin has changed, which may affect connection settings.

Let's analyze the provided code for specific query issues that may arise from the upgrade.

---

## Failing Queries and Suggested Fixes

### 1. Query in `selectMyOfficeTruckViewFlag`

#### Original Query
```sql
SELECT
    truck_view_flag
FROM office
WHERE
    office_no = $office_no
    AND deletedAt IS NULL
LIMIT 1
```

#### Problem
The usage of `$` for binding variables is deprecated in some contexts. This query may also fail if `office_no` is a reserved keyword.

#### Suggested Fix
Replace `$office_no` with `:office_no` or use backticks if `office_no` is a reserved keyword.

```ts
const sql = `
    SELECT
        truck_view_flag
    FROM office
    WHERE
        office_no = :office_no
        AND deletedAt IS NULL
    LIMIT 1
`;
```

### 2. Query in `selectDispatchWeeklyTimelineInfo`

#### Original Query
```sql
CASE
    WHEN dr.supplier_no IS NOT NULL THEN ds.corporation_name
    WHEN tl.timeline_type IN (1,2) THEN COALESCE(do.corporation_name,ds.corporation_name,'')
    WHEN tl.timeline_type = 3 THEN COALESCE(ys.corporation_name,yo.corporation_name,'')
END AS corporation_name
```

#### Problem
The `CASE` statement is still valid, but ensure that all identifiers are not reserved keywords. Additionally, using `IFNULL` can be replaced with `COALESCE`.

#### Suggested Fix
Use `COALESCE` consistently and verify that none of the identifiers are reserved keywords.

```sql
COALESCE(
    CASE
        WHEN dr.supplier_no IS NOT NULL THEN ds.corporation_name
        WHEN tl.timeline_type IN (1,2) THEN COALESCE(do.corporation_name, ds.corporation_name)
        WHEN tl.timeline_type = 3 THEN COALESCE(ys.corporation_name, yo.corporation_name)
    END, ''
) AS corporation_name
```

### 3. Query in `selectDispatchWeeklyChipInfo`

#### Original Query
```sql
IFNULL(cg.item_name,'') as item_name
```

#### Problem
While still valid, consider using `COALESCE()` for better standard compliance.

#### Suggested Fix
```sql
COALESCE(cg.item_name, '') as item_name
```

### 4. Subquery in `selectDispatchWeeklyChipInfo`

#### Original Subquery
```sql
SELECT
    clpMIN.cargo_load_place_no
FROM
    cargo_load_place clpMIN
WHERE
    clpMIN.cargo_no = cg.cargo_no
    AND clpMIN.load_place_type = 1
    AND (clpMIN.deletedAt > now() OR clpMIN.deletedAt IS NULL)
ORDER BY
    clpMIN.load_sort_no ASC
LIMIT 1
```

#### Problem
The use of `now()` might need to be replaced with `CURRENT_TIMESTAMP` for better clarity and compliance.

#### Suggested Fix
```sql
SELECT
    clpMIN.cargo_load_place_no
FROM
    cargo_load_place clpMIN
WHERE
    clpMIN.cargo_no = cg.cargo_no
    AND clpMIN.load_place_type = 1
    AND (clpMIN.deletedAt > CURRENT_TIMESTAMP OR clpMIN.deletedAt IS NULL)
ORDER BY
    clpMIN.load_sort_no ASC
LIMIT 1
```

### 5. General Changes
- Review all uses of `IFNULL()` and replace with `COALESCE()`.
- Ensure that no identifiers used in the SQL statements are reserved keywords in MySQL 8.0.
- Update connection settings if necessary due to changes in the default authentication plugin.

---

## Conclusion

The migration from MySQL 5.7 to 8.0 may require updates to SQL queries for compatibility due to changes in reserved keywords, preferred functions, and improved standards. The suggested changes provided in this report will help in aligning the existing queries with the requirements of MySQL 8.0. Always ensure to test the updated queries thoroughly in a staging environment before deploying them to production.