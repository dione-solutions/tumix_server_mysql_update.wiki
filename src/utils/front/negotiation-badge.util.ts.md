# SQL Query Migration Report for MySQL 8.0

This report outlines the issues found in the TypeScript code after migrating from MySQL version 5.7 to version 8.0. It identifies the failing SQL queries and provides solutions for updating them to be compatible with the new database version.

## Summary of Changes in MySQL 8.0

MySQL 8.0 introduced several changes that affect how certain SQL queries operate, especially concerning handling of `NULL` values, stricter conditions for `GROUP BY`, and the use of `LIMIT` in subqueries.

### 1. Use of `NOW()` vs. `CURRENT_TIMESTAMP`

**Problem**: 
In MySQL 8.0, the use of `NOW()` in conditions may lead to unexpected results if the server time zone settings are not handled correctly. 

**Affected Query**:
```sql
AND (clpMAX.deletedAt > NOW() OR clpMAX.deletedAt IS NULL)
```

**Solution**: 
Replace `NOW()` with `CURRENT_TIMESTAMP` to ensure consistency across different environments.

**Updated Query**:
```sql
AND (clpMAX.deletedAt > CURRENT_TIMESTAMP OR clpMAX.deletedAt IS NULL)
```

### 2. Handling of `LIMIT` in Subqueries

**Problem**: 
MySQL 8.0 has stricter rules regarding the use of `LIMIT` in subqueries. If the subquery is not correlated correctly, it may throw an error.

**Affected Query**:
```sql
LIMIT 1
```

**Solution**: 
Ensure that the subquery is correlated properly to avoid ambiguity. If necessary, use `ROW_NUMBER()` for better control over the result set.

**Updated Query**:
```sql
SELECT clpMAX.cargo_load_place_no
FROM cargo_load_place clpMAX
WHERE clpMAX.cargo_no = c6.cargo_no
AND clpMAX.load_place_type = 2
AND (clpMAX.deletedAt > CURRENT_TIMESTAMP OR clpMAX.deletedAt IS NULL)
ORDER BY clpMAX.load_sort_no DESC
LIMIT 1
```

### 3. Use of Bind Parameters

**Problem**: 
The use of bind parameters with `$` is not compatible with Sequelize. Instead, it should use `:` for named parameters.

**Affected Query**:
```sql
and cnn1.user_no = $user_no
```

**Solution**: 
Change `$user_no` to `:user_no`.

**Updated Query**:
```sql
and cnn1.user_no = :user_no
```

### 4. Handling of `CURRENT_DATE()`

**Problem**: 
In MySQL 8.0, certain functions may behave differently when used in conditions. It is advisable to use `CURDATE()` instead of `CURRENT_DATE()` for clarity.

**Affected Query**:
```sql
and DATE_ADD(td6.from_date, INTERVAL 1 DAY) > current_date()
```

**Solution**: 
Replace `current_date()` with `CURDATE()`.

**Updated Query**:
```sql
and DATE_ADD(td6.from_date, INTERVAL 1 DAY) > CURDATE()
```

## Mocked Example of Updated Queries

### Updated `cargoBadgeCount` Method

```ts
public static cargoBadgeCount(officeNo: number, teamNo: number, userNo: number): Promise<any> {
    return new Promise((resolve, reject) => {
        var sql = `
        select
        count(distinct c6.cargo_no) cargo_badge_count
        from cargo_negotiation_notification cnn1
        join cargo_negotiation cn2
         on cn2.cargo_negotiation_no = cnn1.cargo_negotiation_no
        join cargo c6
         on c6.cargo_no = cn2.cargo_no
        JOIN cargo_load_place AS clpTo
         ON clpTo.cargo_no = c6.cargo_no
         AND clpTo.cargo_load_place_no = (
          SELECT
          clpMAX.cargo_load_place_no
          FROM
          cargo_load_place clpMAX
          WHERE
          clpMAX.cargo_no = c6.cargo_no
          AND
          clpMAX.load_place_type = 2
          AND
          ( clpMAX.deletedAt > CURRENT_TIMESTAMP OR clpMAX.deletedAt IS NULL )
          ORDER BY clpMAX.load_sort_no DESC
          LIMIT 1
         )
       
       where
        (cnn1.deletedAt > CURRENT_TIMESTAMP or cnn1.deletedAt is null)
       and (cn2.deletedAt > CURRENT_TIMESTAMP or cn2.deletedAt is null)
       and cnn1.user_no = :user_no
       AND NOW() < DATE_ADD(clpTo.load_date, INTERVAL 1 DAY)
        `;

        let bind = {
            office_no: officeNo,
            team_no: teamNo,
            user_no: userNo,
        }

        sequelize.query(sql, {
            type: QueryTypes.SELECT,
            bind: bind,
        })
            .then(result => {
                resolve(result)
            })
            .catch(err => {
                console.trace('ApplicationErrorStackTrace');
                console.dir(err);
                reject(err);
            })
    })
}
```

### Updated `truckBadgeCount` Method

```ts
public static truckBadgeCount(officeNo: number, teamNo: number, userNo: number): Promise<any> {
    return new Promise((resolve, reject) => {
        var sql = `
        select
        count(distinct td6.truck_detail_no) truck_badge_count
       
       from truck_negotiation_notification cnn1
        join truck_negotiation cn2
         on cn2.truck_negotiation_no = cnn1.truck_negotiation_no
        join truck_detail td6
         on td6.truck_detail_no = cn2.truck_detail_no
          
       where
        (cnn1.deletedAt > CURRENT_TIMESTAMP or cnn1.deletedAt is null)
        and (cn2.deletedAt > CURRENT_TIMESTAMP or cn2.deletedAt is null)
        and (td6.deletedAt > CURRENT_TIMESTAMP or td6.deletedAt is null)
        and cnn1.user_no = :user_no
        and DATE_ADD(td6.from_date, INTERVAL 1 DAY) > CURDATE()
        `;

        let bind = {
            office_no: officeNo,
            team_no: teamNo,
            user_no: userNo,
        }

        sequelize.query(sql, {
            type: QueryTypes.SELECT,
            bind: bind,
        })
            .then(result => {
                resolve(result)
            })
            .catch(err => {
                console.trace('ApplicationErrorStackTrace');
                console.dir(err);
                reject(err);
            })
    })
}
```

## Conclusion

The SQL queries in the TypeScript code presented several compatibility issues with MySQL 8.0. By addressing the use of date functions, bind parameters, and ensuring proper subquery handling, the queries can be updated to function correctly with the new version of the database. Implementing these changes should resolve the issues and improve the reliability of the application.