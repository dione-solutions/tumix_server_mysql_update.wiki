# SQL Queries Compatibility Issues Report: Migration from MySQL 5.7 to 8.0

## Overview
The migration from MySQL 5.7 to 8.0 introduces several changes in SQL syntax and behavior, leading to potential issues with existing queries. This report outlines the identified segments of the TypeScript code that may fail due to these changes and provides suggested updates for compatibility.

### 1. **JSON Functions**
**Problem:** MySQL 8.0 has improved support for JSON data types and functions. Queries relying on JSON manipulation might need adjustments for better compatibility. For example, `JSON_EXTRACT` or `JSON_UNQUOTE` may behave differently.

**Affected Code:**
```typescript
const attendanceResult = await AttendanceUtil.getCsvAttendanceData(rj, user);
```

**Suggested Update:**
- Ensure that any JSON operations are using the latest functions.
- Validate the database schema to ensure JSON fields are correctly defined.

**Mocked Example:**
```sql
-- Before (MySQL 5.7)
SELECT JSON_UNQUOTE(JSON_EXTRACT(data, '$.field')) FROM table;

-- After (MySQL 8.0)
SELECT JSON_UNQUOTE(data->'$.field') FROM table;
```

### 2. **Strict SQL Mode**
**Problem:** MySQL 8.0 has stricter SQL modes enabled by default. This can lead to issues with queries that previously allowed implicit type conversions or null values.

**Affected Code:**
```typescript
const driverInfo = await AttendanceUtil.selectDriverResultInfoAdvance(officeNo, cond);
```

**Suggested Update:**
- Review queries to ensure they handle data types and null values explicitly.
- Modify the application logic to validate input data before querying.

**Mocked Example:**
```sql
-- Before (MySQL 5.7)
SELECT * FROM drivers WHERE driver_no = NULL;  -- Implicit conversion

-- After (MySQL 8.0)
SELECT * FROM drivers WHERE driver_no IS NULL;  -- Explicit check
```

### 3. **Default Authentication Plugin**
**Problem:** MySQL 8.0 uses a new default authentication plugin, which may affect connections if the application is not configured to use it.

**Affected Code:**
```typescript
// Database connection code should be reviewed
```

**Suggested Update:**
- Ensure the database connection settings are compatible with the new default authentication plugin (caching_sha2_password).

**Mocked Example:**
```json
{
  "username": "user",
  "password": "password",
  "host": "localhost",
  "port": 3306,
  "authPlugin": "mysql_native_password"  // Add this if necessary
}
```

### 4. **Removed Features**
**Problem:** Some features and syntax may have been deprecated or removed in MySQL 8.0, leading to potential SQL errors.

**Affected Code:**
```typescript
const truckPlaceResult = await DriverDaoUtil.getTruckPlace(office_no, driverNo, handleStartDate, handleEndDatetime);
```

**Suggested Update:**
- Check the SQL queries in the `DriverDaoUtil.getTruckPlace` method for any deprecated syntax or features.

**Mocked Example:**
```sql
-- Before (MySQL 5.7)
SELECT SQL_CALC_FOUND_ROWS * FROM table LIMIT 10;

-- After (MySQL 8.0)
SELECT * FROM table LIMIT 10;  -- Remove SQL_CALC_FOUND_ROWS
```

### 5. **Indexing and Performance Changes**
**Problem:** MySQL 8.0 has introduced improvements and changes in indexing, which may affect query performance and execution plans.

**Affected Code:**
```typescript
const attendanceResult = await AttendanceUtil.selectAttendanceAdvance(officeNo, driverResultInfo);
```

**Suggested Update:**
- Analyze execution plans for complex queries and consider adding or modifying indexes to improve performance.

**Mocked Example:**
```sql
-- Before (MySQL 5.7)
CREATE INDEX idx_name ON table(column);

-- After (MySQL 8.0)
CREATE INDEX idx_name ON table(column) USING BTREE;  -- Specify index type if required
```

### Conclusion
The migration to MySQL 8.0 requires careful review and updating of the existing SQL queries in the TypeScript code. By addressing the compatibility issues outlined above, the application can function correctly with the new database version. It is recommended to conduct thorough testing after making these changes to ensure stability and performance.