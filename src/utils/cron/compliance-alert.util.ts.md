# SQL Compatibility Report for MySQL 8.0 Migration

This report outlines the issues identified in the TypeScript code after migrating the SQL database from version 5.7 to version 8.0. Each SQL query that is likely to fail is documented along with suggested modifications to ensure compatibility with MySQL 8.0.

## 1. Query: `updateAlertDatetimeForOverbindingTime`

### Problem Description:
The `NOW()` function is used in the `WHERE` clause to compare timestamps. In MySQL 8.0, there are stricter rules regarding the evaluation of expressions involving `NOW()` and other time-related functions. 

### Suggested Update:
Replace `NOW()` with `CURRENT_TIMESTAMP` for better readability and consistency.

### Mocked Example:
```sql
UPDATE 
  compliance_alert
SET
  alert_datetime = CURRENT_TIMESTAMP
WHERE
  alert_type = 1
  AND alert_datetime IS NULL
  AND alert_schedule_datetime < CURRENT_TIMESTAMP
  AND updatedAt > ( CURRENT_TIMESTAMP - INTERVAL 1 DAY )
  AND deletedAt IS NULL
```

## 2. Query: `updateDeletedAtForNotMailAddress`

### Problem Description:
The `INNER JOIN` syntax is not supported in the `UPDATE` statement in the same way it was in MySQL 5.7. MySQL 8.0 requires a different structure for updating records that involve joins.

### Suggested Update:
Use a subquery in the `WHERE` clause instead of attempting to join directly in the `UPDATE` statement.

### Mocked Example:
```sql
UPDATE 
  compliance_alert AS ca
SET
  ca.deletedAt = CURRENT_TIMESTAMP
WHERE
  ca.compliance_alert_no IN (
    SELECT 
      ca.compliance_alert_no
    FROM 
      compliance_alert AS ca
    INNER JOIN driver AS d ON d.office_no = ca.office_no AND d.driver_no = ca.driver_no AND d.deletedAt IS NULL
    INNER JOIN compliance_alert_destination AS cad ON cad.labor_regulations_no = d.labor_regulations_no AND cad.notification_setting = 1 AND cad.deletedAt IS NULL
    LEFT JOIN mail_group AS mg ON mg.mail_group_no = cad.mail_group_no AND mg.deletedAt IS NULL
    LEFT JOIN mail_group_user AS mgu ON mgu.mail_group_no = mg.mail_group_no AND mgu.deletedAt IS NULL
    LEFT JOIN improvement_standards_mail_destination AS ism ON ism.improvement_standards_mail_destination_no = mgu.improvement_standards_mail_destination_no AND ism.deletedAt IS NULL
    LEFT JOIN user AS u ON u.user_no = mgu.user_no AND u.deletedAt IS NULL
    WHERE 
      ca.alert_datetime IS NOT NULL
      AND ca.send_mail_datetime IS NULL
      AND ca.updatedAt > ( CURRENT_TIMESTAMP - INTERVAL 1 DAY )
      AND ca.deletedAt IS NULL
      AND ( cad.mail_group_no IS NULL OR mgu.user_no IS NULL OR (u.mail_address IS NULL AND ism.mail_user_mail_address IS NULL) )
  )
```

## 3. Query: `getAlertList`

### Problem Description:
The use of the `LEFT JOIN` and `INNER JOIN` is still valid, but it's important to ensure that any columns used in the `WHERE` clause are indexed properly. Additionally, the `CASE` statement could be optimized for better performance.

### Suggested Update:
No major structural changes are necessary, but it is recommended to review the indexes on the columns involved in joins and conditions.

### Mocked Example:
```sql
SELECT
  ca.*
  , d.labor_regulations_no AS labor_regulations_no
  , cad.alert_type AS alert_type
  , cad.mail_group_no AS mail_group_no
  , mgu.user_no AS user_no
  , u.first_name AS first_name
  , COALESCE(u.mail_address, ism.mail_user_mail_address) AS mail_address
FROM
  compliance_alert AS ca
INNER JOIN driver AS d ON d.office_no = ca.office_no AND d.driver_no = ca.driver_no AND d.deletedAt IS NULL
INNER JOIN compliance_alert_destination AS cad ON cad.labor_regulations_no = d.labor_regulations_no AND cad.notification_setting = 1 AND cad.deletedAt IS NULL AND ca.alert_type = cad.alert_type
LEFT JOIN mail_group AS mg ON mg.mail_group_no = cad.mail_group_no AND mg.deletedAt IS NULL
LEFT JOIN mail_group_user AS mgu ON mgu.mail_group_no = mg.mail_group_no AND mgu.deletedAt IS NULL
LEFT JOIN improvement_standards_mail_destination AS ism ON ism.improvement_standards_mail_destination_no = mgu.improvement_standards_mail_destination_no AND ism.deletedAt IS NULL
LEFT JOIN user AS u ON u.user_no = mgu.user_no AND u.deletedAt IS NULL
WHERE
  ca.alert_datetime IS NOT NULL
  AND ca.send_mail_datetime IS NULL
  AND ca.updatedAt > ( CURRENT_TIMESTAMP - INTERVAL 1 DAY )
  AND ca.deletedAt IS NULL
ORDER BY ca.compliance_alert_no
```

## 4. Query: `updateSendMaildatetime`

### Problem Description:
Using `IN (:alertNos)` in the `WHERE` clause can lead to issues if the array is empty or contains NULL values. MySQL 8.0 is stricter about NULL handling.

### Suggested Update:
Ensure that `alertNos` is an array without NULL values before passing it to the query. Additionally, consider using `FIND_IN_SET()` for better handling of lists.

### Mocked Example:
```sql
UPDATE 
  compliance_alert
SET
  send_mail_datetime = CURRENT_TIMESTAMP
WHERE
  compliance_alert_no IN (:alertNos) AND :alertNos IS NOT NULL
```

### Conclusion
The above queries should be reviewed and updated to ensure compatibility with MySQL 8.0. Special attention should be given to JOIN syntax in `UPDATE` statements, the handling of NULL values, and the use of time functions. Testing each query in a development environment is recommended after making these changes.