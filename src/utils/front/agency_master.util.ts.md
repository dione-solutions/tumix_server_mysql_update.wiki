# Report on SQL Query Compatibility Issues After Upgrade to MySQL 8.0

## Overview
After upgrading from MySQL 5.7 to 8.0, certain SQL queries may fail due to changes in the database's SQL syntax, reserved keywords, or default settings. This report identifies potential issues in the provided TypeScript code and suggests necessary modifications to ensure compatibility with MySQL 8.0.

## Identified Issues

### 1. Use of Reserved Keywords
In MySQL 8.0, certain words may be reserved keywords that can cause conflicts when used as column names or identifiers. The column name `deletedAt` is a potential candidate for this issue.

#### Problem
Using `deletedAt` without backticks can lead to syntax errors because it may be interpreted as a reserved keyword.

#### Suggested Fix
Wrap the column name in backticks to ensure it is treated as an identifier.

**Updated Query Example:**
```sql
SELECT 
    agency_master_no,
    company,
    office_name,
    company_short_name,
    sort_no,
    `deletedAt`,  -- Wrapped in backticks
    created_user_no,
    createdAt,
    updated_user_no,
    updatedAt
FROM
    agency_master 
ORDER BY 
    agency_master.sort_no ASC;
```

### 2. Default SQL Modes
MySQL 8.0 introduces stricter SQL modes by default, which can affect the behavior of certain queries. For instance, if the database is set to `STRICT_TRANS_TABLES`, it will reject invalid data types or missing values.

#### Problem
If the `agency_master` table has columns that can contain null values, the query might fail if it tries to insert or update records with invalid data.

#### Suggested Fix
Ensure that the application logic correctly handles null values and adheres to the new SQL modes. If necessary, modify the database schema to allow for default values or adjust the application logic to handle these cases.

**Example of Handling Null Values:**
```ts
const AgencyMasterList = result.map(it => {
    return {
        agency_master_no: it.agency_master_no,
        company: it.company || 'N/A',  // Default value for company
        office_name: it.office_name || 'N/A',  // Default value for office_name
        company_short_name: it.company_short_name || 'N/A',  // Default value for company_short_name
        sort_no: it.sort_no,
    }
});
```

### 3. Changes in Default Character Set
MySQL 8.0 uses `utf8mb4` as the default character set instead of `latin1`. If the database or tables were created using `latin1`, there could be issues related to character encoding.

#### Problem
If the application expects a specific character set, it may encounter problems when retrieving or storing data.

#### Suggested Fix
Verify the character set of the database and tables. If necessary, convert them to `utf8mb4` to ensure compatibility with a wider range of characters.

**Example of Changing Character Set:**
```sql
ALTER TABLE agency_master CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

## Conclusion
The upgrade from MySQL 5.7 to 8.0 may cause compatibility issues due to reserved keywords, stricter SQL modes, and changes in default character sets. It is essential to review and update SQL queries accordingly, ensuring identifiers are properly formatted, handling null values, and verifying character sets. By implementing the suggested fixes, the code should function correctly with MySQL 8.0.