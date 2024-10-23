# SQL Query Update Report for Migration from MySQL 5.7 to 8.0

## Overview
The transition from MySQL 5.7 to 8.0 has introduced several significant changes that may affect existing SQL queries. This report identifies potential issues in the provided TypeScript code, particularly in the SQL queries, and suggests necessary modifications to ensure compatibility with MySQL 8.0.

## Identified Issues

### 1. Use of `CURRENT_TIME()`

**Problem**: The query uses `CURRENT_TIME()` for checking the `deletedAt` fields. In MySQL 8.0, it's more common to use `NOW()` or `CURRENT_TIMESTAMP` for such comparisons, especially when dealing with datetime fields.

**Affected Code**:
```sql
AND ( 
    cargoQsha.deletedAt > CURRENT_TIME () 
    OR cargoQsha.deletedAt IS NULL
)
```

**Suggested Update**:
Replace `CURRENT_TIME()` with `NOW()` or `CURRENT_TIMESTAMP`.

**Updated Code**:
```sql
AND ( 
    cargoQsha.deletedAt > NOW() 
    OR cargoQsha.deletedAt IS NULL
)
```

### 2. Implicit Data Type Conversion

**Problem**: MySQL 8.0 is stricter regarding implicit data type conversions. If any of the variables (like `self_office_no`) are not properly cast to the expected types, it may lead to errors.

**Affected Code**:
```typescript
const self_office_no = rj.self_office_no;
```

**Suggested Update**:
Ensure that `self_office_no` is properly cast to the expected type (e.g., integer).

**Updated Code**:
```typescript
const self_office_no = Number(rj.self_office_no);
```

### 3. Handling of JSON Data Types

**Problem**: If the database schema is using JSON columns, MySQL 8.0 has introduced new functions and stricter validation for JSON data. Ensure that any JSON operations are using the appropriate functions.

**Affected Code**: Not explicitly shown in the code snippet, but any JSON handling should be reviewed.

**Suggested Update**:
Use `JSON_UNQUOTE()` or `JSON_EXTRACT()` as necessary for handling JSON data correctly.

### 4. Use of `bind` in Sequelize Query

**Problem**: The `bind` option is being used in the query, but the actual values are included directly in the SQL string. This can lead to SQL injection vulnerabilities.

**Affected Code**:
```sql
${self_office_no}
```

**Suggested Update**:
Use parameterized queries to pass values safely.

**Updated Code**:
```typescript
let sql = `
...
AND ( Cargo.created_office_no = :self_office_no
...
`;
sequelize.query(sql, {
    nest: true,
    type: QueryTypes.SELECT,
    replacements: {
        self_office_no: self_office_no,
        cargo_no_cond: cargo_no_cond
    }
})
```

## Mocked Example

### Original Query Snippet
```sql
AND ( 
    Cargo.deletedAt > CURRENT_TIME () 
    OR Cargo.deletedAt IS NULL
)
```

### Updated Query Snippet
```sql
AND ( 
    Cargo.deletedAt > NOW() 
    OR Cargo.deletedAt IS NULL
)
```

### Original Binding
```typescript
bind:{
    self_office_no: self_office_no,
    cargo_no_cond: cargo_no_cond
}
```

### Updated Binding
```typescript
replacements: {
    self_office_no: self_office_no,
    cargo_no_cond: cargo_no_cond
}
```

## Conclusion
The identified issues primarily revolve around the use of deprecated functions, data type handling, and parameterized queries. By implementing the suggested updates, the code should function correctly in MySQL 8.0. It's essential to thoroughly test the updated queries to ensure compatibility and correctness.