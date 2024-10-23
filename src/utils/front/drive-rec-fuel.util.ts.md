# Report on SQL Query Failures After Database Upgrade from MySQL 5.7 to 8.0

After the upgrade from MySQL 5.7 to 8.0, certain SQL queries within the TypeScript code located at `tumix_server\src\utils\front\drive-rec-fuel.util.ts` have begun to fail. Below is a detailed report on the identified issues and proposed fixes.

## 1. Query Parameterization Issue

### Failing Queries:
- **`select` Method**
- **`getSelectSeq` Method**
- **`selectTruckNumbers` Method**

### Problem Description:
In MySQL 8.0, the usage of `$parameter_name` for binding values in SQL queries is not supported. Instead, the `:parameter_name` syntax should be used for named parameters.

### Example of Failing Query:
```sql
select 
    drive_rec_fuel_no,
    office_no,
    driving_date,
    driver_no,
    truck_no,
    driving_no,
    ref_driving_id,
    fuel_type,
    fuel_place,
    CAST(fuel_quantity AS CHAR) AS fuel_quantity,
    fuel_amount,
    CAST(fuel_distance AS CHAR) AS fuel_distance
from 
    drive_rec_fuel
where 
    office_no = $office_no
    and driving_date = $driving_date
    and driver_no = $driver_no
```

### Proposed Solution:
Update the parameter binding syntax throughout the queries to use `:` instead of `$`.

### Updated Query:
```sql
select 
    drive_rec_fuel_no,
    office_no,
    driving_date,
    driver_no,
    truck_no,
    driving_no,
    ref_driving_id,
    fuel_type,
    fuel_place,
    CAST(fuel_quantity AS CHAR) AS fuel_quantity,
    fuel_amount,
    CAST(fuel_distance AS CHAR) AS fuel_distance
from 
    drive_rec_fuel
where 
    office_no = :office_no
    and driving_date = :driving_date
    and driver_no = :driver_no
```

## 2. Use of `force: true` in Deletion Queries

### Failing Queries:
- **`delete` Method**
- **`deleteByDrivingNo` Method**
- **`bulkDelete` Method**
- **`bulkDeleteById` Method**

### Problem Description:
In MySQL 8.0, the `force: true` option in Sequelize for deletion may cause issues if the underlying table has foreign key constraints that are not set to cascade on delete.

### Proposed Solution:
Consider using `soft delete` if applicable or ensure that the foreign key constraints are properly configured. If physical deletion is required, the foreign key constraints should be handled appropriately.

### Updated Code Example for Soft Delete:
```ts
public static delete(driveRecFuelNo: number, t: Transaction): Promise<any> {
    return new Promise((resolve, reject) => {
        DriveRecFuel.destroy({
            where: {
                drive_rec_fuel_no: driveRecFuelNo,
            },
            transaction: t
        }).then(result => {
            return resolve(result);
        }).catch(err => {
            console.trace('ApplicationErrorStackTrace');
            console.dir(err);
            return reject(err);
        });
    });
}
```

## 3. Substring Index Issue

### Failing Query:
- **`selectByRefDrivingId` Method**

### Problem Description:
The use of `SUBSTRING_INDEX` in MySQL 8.0 might require additional handling depending on the input format and if the string is properly formatted. If `ref_driving_id` does not contain the expected format, it may lead to unexpected results.

### Example of Failing Query:
```sql
SELECT T1.drive_rec_fuel_no
FROM (
    SELECT drive_rec_fuel_no
    , SUBSTRING_INDEX(ref_driving_id, '-', 1) AS ref_driving_id
    FROM drive_rec_fuel
    WHERE office_no = :officeNo
    ...
)T1
WHERE T1.ref_driving_id IN (:ids)
```

### Proposed Solution:
Ensure that the input to `SUBSTRING_INDEX` is validated and formatted correctly. Additionally, confirm that the `IN` clause is properly formed.

### Updated Code Example:
Ensure that `refDrivingIds` is properly formatted and validated before passing to the query.

## Conclusion

The upgrade from MySQL 5.7 to 8.0 has introduced several breaking changes in SQL syntax and behavior. The identified issues primarily relate to query parameterization, deletion semantics, and string manipulation functions. By following the proposed solutions, the queries should be updated to work seamlessly with MySQL 8.0. 

Further testing is recommended to ensure that all functionalities work as expected after the changes are implemented.