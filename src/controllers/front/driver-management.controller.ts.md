# SQL Query Migration Report

## Overview
This report identifies potential SQL queries in the TypeScript code that may fail due to the migration from MySQL 5.7 to 8.0. Changes in SQL syntax, reserved keywords, and stricter SQL modes in MySQL 8.0 can lead to errors in previously functioning queries.

### Common Issues in MySQL 8.0:
1. **Reserved Keywords**: Some identifiers may now be reserved keywords.
2. **Strict SQL Mode**: MySQL 8.0 has stricter default SQL modes that can affect the behavior of queries, particularly with NULL values and data type mismatches.
3. **JSON Functions**: Changes in JSON handling and functions.
4. **Default Authentication Plugin**: MySQL 8.0 uses `caching_sha2_password` by default, which may lead to compatibility issues with older clients.

## Identified Issues and Fixes

### 1. Use of Reserved Keywords
**Problem**: If any column names or table names are now reserved keywords in MySQL 8.0, they need to be enclosed in backticks.

**Example**:
```ts
const result = await UseExternalDataSetting.findAll({
    attributes: [
        'office_no',
        [sequelize.col('gs.setting_value'), 'ref_data_type'],
        'use_flag',
        'belong_use_flag'
    ],
    where: {
        office_no: session.office_no
    },
    // additional code...
});
```

**Fix**: Ensure `office_no`, `use_flag`, and `belong_use_flag` are not reserved keywords. If they are, update the query as follows:

```ts
const result = await UseExternalDataSetting.findAll({
    attributes: [
        '`office_no`',
        [sequelize.col('gs.setting_value'), 'ref_data_type'],
        '`use_flag`',
        '`belong_use_flag`'
    ],
    where: {
        '`office_no`': session.office_no
    },
    // additional code...
});
```

### 2. Strict SQL Mode Issues
**Problem**: Queries that previously allowed NULLs or had implicit type conversions may now throw errors.

**Example**:
```ts
const driver = await Driver.findOne({ where: { driver_no: rj.driver_no, office_no: session.office_no }, transaction: tran });
```

**Fix**: Ensure that the values being compared are of the same type and handle NULL values appropriately. If `driver_no` could be NULL, check for that explicitly.

```ts
const driver = await Driver.findOne({
    where: {
        driver_no: rj.driver_no ?? null,
        office_no: session.office_no
    },
    transaction: tran
});
```

### 3. JSON Functions
**Problem**: If any JSON functions are used, ensure they are compatible with MySQL 8.0.

**Example**:
```ts
const results = await AddressSearchUtil.getPlaceIDFromLatLon([lat, lon]);
```

**Fix**: If using JSON data, ensure the structure and queries are compatible with MySQL 8.0’s JSON functions. If necessary, update the data handling logic.

### 4. Authentication Issues
**Problem**: Clients connecting to the MySQL 8.0 server might face authentication issues.

**Fix**: Update the database connection settings to use the new default authentication plugin or ensure that the MySQL server is configured to accept the old `mysql_native_password` plugin.

```ts
// When creating a connection
const sequelize = new Sequelize('database', 'username', 'password', {
    host: 'localhost',
    dialect: 'mysql',
    dialectOptions: {
        // Add this line to use old authentication
        authPlugins: {
            mysql_native_password: () => { return true; }
        }
    }
});
```

## Conclusion
The migration from MySQL 5.7 to 8.0 may require updates to SQL queries within the TypeScript code to accommodate changes in reserved keywords, stricter SQL modes, and updated JSON functions. Careful testing and validation of the queries against MySQL 8.0 are essential to ensure functionality and performance.

### Next Steps
1. Review all SQL queries for reserved keywords and update them as needed.
2. Validate all strict mode impacts, especially regarding NULL handling and data types.
3. Test the application thoroughly in a MySQL 8.0 environment to identify any additional issues.