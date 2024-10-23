# SQL Query Migration Report for MySQL 8.0 Upgrade

This report identifies potential SQL queries in the provided TypeScript code that may fail due to changes in SQL syntax and behavior introduced in MySQL 8.0. For each identified query, a description of the problem is provided along with a mocked example and the necessary modifications to ensure compatibility with the new database version.

## 1. **Use of `NOW()` in Update Statements**

### Problem:
In MySQL 8.0, the behavior of the `NOW()` function has not changed, but it's generally recommended to avoid using it directly in SQL statements for better performance and consistency. Instead, it's preferable to use a bind variable for the timestamp.

### Affected Queries:
- All update queries that use `NOW()`.

### Example:
```sql
UPDATE drive_rec_base
SET updatedAt = NOW()
WHERE driving_no = :driving_no
```

### Update:
Replace `NOW()` with a bind variable.

```ts
const sql = `
    UPDATE 
        drive_rec_base
    SET 
        updatedAt = :currentTimestamp
    WHERE 
        driving_no = :driving_no
`;

return sequelize.query(sql, {
    replacements: {
        currentTimestamp: new Date(),
        driving_no: driving_no
    },
});
```

---

## 2. **Use of `CONVERT()` for DateTime**

### Problem:
The use of `CONVERT(:startDatetime, datetime)` might lead to issues if the input format is not compatible with MySQL 8.0's datetime standards. While it generally works, it's advisable to ensure that the input format is strictly adhered to.

### Affected Queries:
- `updateStartDigitacho`
- `updateLeavesDigitacho`
- `updateStampDigitachoTime`

### Example:
```sql
DATE_FORMAT(DATE_SUB(CONVERT(:startDatetime, datetime), INTERVAL :externalTachographAdjustStartTime MINUTE), '%Y/%m/%d %H:%i:00')
```

### Update:
Ensure that `startDatetime` is in the correct format before passing it to the query, or use `CAST` instead of `CONVERT`.

```ts
const sql = `
    UPDATE 
        drive_rec_base
    SET 
        start_datetime = DATE_FORMAT(DATE_SUB(CAST(:startDatetime AS DATETIME), INTERVAL :externalTachographAdjustStartTime MINUTE), '%Y/%m/%d %H:%i:00')
    WHERE 
        driving_no = :driving_no
`;
```

---

## 3. **Handling of JSON and Array Variables**

### Problem:
MySQL 8.0 introduced new JSON functions and changes in how arrays are handled. The use of `IN (:driveRecPlaceNos)` may not work if `driveRecPlaceNos` is an array. 

### Affected Queries:
- `getDriveRecPlaceForBeforeMove`
- `getDriveRecRestForBeforeMove`
- `getDriveRecFuelForBeforeMove`
- `getDriveRecHighWayForBeforeMove`
- `getDriveRecTruckForBeforeMove`

### Example:
```sql
WHERE drive_rec_place_no IN (:driveRecPlaceNos)
```

### Update:
You need to use Sequelize's `Op.in` operator for array handling.

```ts
const sql = `
    SELECT 
        drive_rec_place_no,
        driving_no,
        ref_driving_id
    FROM 
        drive_rec_place 
    WHERE 
        driving_date = :drivingDate AND 
        drive_rec_place_no IN (:driveRecPlaceNos) AND 
        deletedAt IS NULL
`;

return sequelize.query(sql, {
    replacements: {
        drivingDate: moment(drivingDate).format('YYYY-MM-DD'),
        driveRecPlaceNos: { [Op.in]: driveRecPlaceNos }
    }
});
```

---

## 4. **Use of `TIME_FORMAT` and `SEC_TO_TIME`**

### Problem:
While the functions `TIME_FORMAT` and `SEC_TO_TIME` are still valid in MySQL 8.0, it’s important to ensure that the input data types are compatible. If the data types passed are not in the expected format, it may throw an error.

### Affected Queries:
- `updateDriveRecBaseForCalcRestTime`

### Example:
```sql
TIME_FORMAT(SEC_TO_TIME(IFNULL(SUM(TIME_TO_SEC(drr.rest_hours)), 0)), '%H:%i:00')
```

### Update:
Ensure that `rest_hours` are properly formatted and that the calling function handles potential null values correctly.

```ts
const sql = `
    UPDATE drive_rec_base drb
    LEFT JOIN (
        SELECT
            drr.driving_no AS driving_no,
            TIME_FORMAT(SEC_TO_TIME(IFNULL(SUM(TIME_TO_SEC(drr.rest_hours)), 0)), '%H:%i:00') AS rest_hours
        FROM
            drive_rec_rest AS drr
        WHERE
            drr.driving_no = :drivingNo AND 
            drr.deletedAt IS NULL
        GROUP BY driving_no
    ) AS drr
    ON drr.driving_no = drb.driving_no
    SET drb.rest_time = drr.rest_hours,
        drb.updatedAt = :currentTimestamp,
        drb.updated_user_no = :userNo
    WHERE 
        drb.driving_no = :drivingNo
`;
```

---

## Conclusion

The transition from MySQL 5.7 to 8.0 introduces several changes that may affect existing SQL queries. It is crucial to review and update the queries to ensure compatibility and performance. The examples provided in this report should serve as a guideline for making the necessary modifications. Always conduct thorough testing after making these changes to confirm that the application behaves as expected.