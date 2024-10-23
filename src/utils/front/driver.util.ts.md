# Report on SQL Query Failures After MySQL Upgrade from 5.7 to 8.0

## Overview
After upgrading from MySQL version 5.7 to version 8.0, certain SQL queries used in the TypeScript code may encounter issues due to changes in SQL syntax, reserved keywords, or other database behaviors. Below are the identified problems with the queries in the provided code, along with suggested fixes.

### 1. **Query in `getDriver` Method**

#### Problem
The query in the `getDriver` method uses the `deletedAt` column in the `ORDER BY` clause. In MySQL 8.0, the handling of null values in the `ORDER BY` clause has changed. If `deletedAt` is nullable, its ordering might not behave as expected.

#### Suggested Fix
To ensure consistent ordering, explicitly handle nulls during sorting. You can modify the `ORDER BY` clause as follows:

```sql
order by 
    d.deletedAt IS NULL, d.deletedAt, d.sei, d.mei
```

#### Mocked Example
```sql
SELECT * FROM driver
ORDER BY deletedAt IS NULL, deletedAt, sei, mei;
```

### 2. **Query in `selectByDriverNumbers` Method**

#### Problem
The method uses an array for the `driver_no` in the `where` clause. In MySQL 8.0, if the array is empty, it may lead to an invalid SQL query.

#### Suggested Fix
Before executing the query, check if `driverNumbers` is empty and handle it accordingly. If empty, return an empty array or handle it as a special case.

#### Mocked Example
```typescript
if (driverNumbers.length === 0) {
    return resolve([]);
}
```

### 3. **Query in `selectByOfficeNo` Method**

#### Problem
Similar to the previous method, this one also could face issues if the `officeNo` is invalid or not present in the database.

#### Suggested Fix
Consider adding validation for `officeNo` to ensure it is a valid number before executing the query.

#### Mocked Example
```typescript
if (!officeNo) {
    return resolve([]);
}
```

### 4. **Query in `selectBylaborRegulations` Method**

#### Problem
The method uses an array for `labor_regulations_no`. Similar to previous methods, if the array is empty, it may lead to an invalid SQL query.

#### Suggested Fix
Check if `laborRegulations` is empty before executing the query.

#### Mocked Example
```typescript
if (laborRegulations.length === 0) {
    return resolve([]);
}
```

### 5. **Query in `selectByDriverNumbersAndlaborRegulations` Method**

#### Problem
This method combines two arrays in the `where` clause. If either array is empty, it may lead to an invalid SQL query.

#### Suggested Fix
Check both `driverNumbers` and `laborRegulations` for emptiness before executing the query.

#### Mocked Example
```typescript
if (driverNumbers.length === 0 && laborRegulations.length === 0) {
    return resolve([]);
}
```

## Conclusion
The upgrade from MySQL 5.7 to 8.0 may cause issues with SQL queries due to changes in handling of null values, reserved keywords, and array-based conditions. The provided fixes and checks should help ensure that the queries execute correctly in the new version. Make sure to thoroughly test the updated queries to confirm their functionality in the upgraded environment.