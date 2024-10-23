# Report on SQL Query Failures After Upgrade to MySQL 8.0

## Overview
Following the upgrade from MySQL 5.7 to 8.0, certain SQL queries in the TypeScript code have started to fail. The main changes in MySQL 8.0 that could impact existing queries include stricter JSON handling, changes in the default authentication plugin, and the removal of certain deprecated features. Below, we will identify the specific queries that are failing, explain the problems, and provide examples of how to update them for compatibility with MySQL 8.0.

### Identified Failing Queries

#### 1. JSON_CONTAINS Usage in `getBroadcastFilesMap`
```ts
const records = await sequelize.query<any>(
    `
    SELECT
        tdma.to_driver_message_admin_no,
        afi.attached_file_info_no,
        afi.file_name,
        afi.file_ext,
        afi.file_address
    FROM
        attached_file_info afi
    INNER JOIN to_driver_message_admin tdma
        ON tdma.to_driver_message_admin_no IN (:to_driver_message_admin_no)
        AND JSON_CONTAINS(tdma.attached_file_info_no, JSON_ARRAY(afi.attached_file_info_no), "$")
    WHERE
        afi.deletedAt IS NULL
    `
, { type: QueryTypes.SELECT, replacements: { to_driver_message_admin_no: messageNos}});
```

##### Problem Description
In MySQL 8.0, the handling of JSON functions has become stricter. If `tdma.attached_file_info_no` is not a valid JSON array, the `JSON_CONTAINS` function will fail. The previous behavior was more lenient, allowing for some flexibility in JSON format.

##### Mocked Example
Suppose `tdma.attached_file_info_no` contains a string that is not a valid JSON array, e.g., `"{1, 2, 3}"`. This will cause the query to fail in MySQL 8.0.

##### Suggested Fix
Ensure that `tdma.attached_file_info_no` is always a valid JSON array before using `JSON_CONTAINS`. You can modify the query as follows:
```sql
AND JSON_CONTAINS(COALESCE(tdma.attached_file_info_no, '[]'), JSON_ARRAY(afi.attached_file_info_no), "$")
```
This change uses `COALESCE` to provide an empty JSON array if `attached_file_info_no` is NULL.

#### 2. Use of `deletedAt` in WHERE Clause
```ts
WHERE
    afi.deletedAt IS NULL
```

##### Problem Description
In MySQL 8.0, if the `deletedAt` column is indexed, querying for `NULL` values can lead to performance issues due to changes in how nulls are handled in indexes. This could lead to slow query performance or even unexpected results if the index is not properly defined.

##### Mocked Example
If there are many rows with non-NULL values, the query may not return results as expected. 

##### Suggested Fix
Consider using a different flag mechanism, such as a `deleted` boolean column. If you cannot change the schema, ensure that the indexing strategy is optimal for your queries. For example:
```sql
WHERE
    afi.deleted = 0
```
This change assumes you have a `deleted` column that indicates whether a record is considered deleted.

### Conclusion
The transition from MySQL 5.7 to 8.0 may require updates to existing SQL queries to ensure compatibility and performance. The identified issues primarily revolve around stricter JSON handling and indexing behavior, which can lead to query failures or performance degradation. The suggested updates should help mitigate these issues and ensure that the application continues to function correctly with the new database version. 

It is essential to thoroughly test these changes in a development environment before deploying them to production.