# SQL Query Update Report for MySQL Version 8.0 Compatibility

## Overview

This report identifies potential issues in the provided TypeScript code that may arise from the upgrade of the SQL database from version 5.7 to version 8.0. MySQL 8.0 introduces several changes and improvements that may affect the functioning of existing queries. Below, we will discuss the specific queries that may fail and how to update them for compatibility.

### 1. Use of `WHERE IN` with Arrays

**Affected Query:**
```ts
const c_l_ps = await CargoLoadPlace.findAll({
    where: {
        cargo_no: cargoNos, // cargoNos is an array
        load_place_type: 2
    },
    ...
});
```

**Problem:**
In MySQL 8.0, using an array directly in the `where` clause may lead to unexpected behavior. The `cargo_no` needs to be explicitly handled as a condition that checks for inclusion in the array.

**Mocked Example:**
```sql
SELECT * FROM cargo_load_place WHERE cargo_no IN (1, 2, 3) AND load_place_type = 2;
```

**Suggested Update:**
You can use the `Op.in` operator from Sequelize to ensure the query correctly checks for inclusion in the array.

**Updated Code:**
```ts
const c_l_ps = await CargoLoadPlace.findAll({
    where: {
        cargo_no: {
            [Op.in]: cargoNos // Use Op.in for array inclusion
        },
        load_place_type: 2
    },
    ...
});
```

### 2. Handling of `ORDER BY` with Non-Indexed Columns

**Affected Query:**
```ts
DriverFileInfo.findAll({
    where: where,
    order : [ 'driver_file_no' ],
})
```

**Problem:**
If `driver_file_no` is not indexed, MySQL 8.0 may optimize differently and lead to performance issues. It is important to ensure that this column is indexed for better performance.

**Mocked Example:**
If you run a query without an index:
```sql
SELECT * FROM driver_file_info ORDER BY driver_file_no;
```
This could lead to a full table scan.

**Suggested Update:**
Ensure that `driver_file_no` is indexed. If not, create an index on that column:
```sql
CREATE INDEX idx_driver_file_no ON driver_file_info(driver_file_no);
```

### 3. Use of `required: true` in Associations

**Affected Query:**
```ts
include:[
    {
        model: DriverFileInfo, as: "driverFileInfos",
        where: {
            driver_file_type: 3
        },
        required: true // INNER JOIN
    }
]
```

**Problem:**
In MySQL 8.0, the behavior of joins can be more strict, especially with `required: true`. Ensure that the associations and data types align correctly to avoid unexpected empty results.

**Mocked Example:**
An inner join that doesn't find matching records:
```sql
SELECT * FROM cargo_load_place
INNER JOIN driver_file_info ON cargo_load_place.driver_file_id = driver_file_info.id
WHERE driver_file_info.driver_file_type = 3;
```

**Suggested Update:**
Double-check the data integrity and relationships. If necessary, modify the query to handle cases where no records are found or make the join optional (`required: false`).

### Conclusion

The above updates are crucial for maintaining compatibility with MySQL 8.0. It is recommended to run test cases after these updates to ensure that the application behaves as expected. Always back up your database before making structural changes, and monitor performance after implementing the suggested indexing strategies.