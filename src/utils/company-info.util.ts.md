# SQL Query Migration Report for TypeScript Code

## Overview
This report identifies SQL queries in the provided TypeScript code that may fail due to changes in MySQL when upgrading from version 5.7 to version 8.0. Each section outlines the specific issue, along with a mocked example and suggestions for updating the queries.

### 1. Query in `updateCompany` Method
**SQL Logic:**
```ts
await Office.update({
    // fields...
}, {
    where: {
        office_no: companyInfo.office_no
    },
    transaction: tran
});
```

**Problem Description:**
The update method is straightforward, but if `office_no` is a string, strict comparisons in MySQL 8.0 may cause issues if the data type is mismatched. 

**Mocked Example:**
```sql
UPDATE office SET ... WHERE office_no = '123'; -- if office_no is an integer type
```

**Solution:**
Ensure that `office_no` is correctly typed and matches the database schema. If it is an integer, convert it to a number:
```ts
where: {
    office_no: Number(companyInfo.office_no)
}
```

---

### 2. Query in `selectOfficeServiceOptions` Method
**SQL Logic:**
```ts
let sql = `
    SELECT ...
    WHERE
        o.office_no = ${office_no}
        AND o.deletedAt IS NULL
        AND s.deletedAt IS NULL
`;
```

**Problem Description:**
Using template literals for SQL queries can lead to SQL injection vulnerabilities and issues with automatic escaping in MySQL 8.0.

**Mocked Example:**
```sql
SELECT ... WHERE o.office_no = 123; -- direct interpolation
```

**Solution:**
Use parameter binding to avoid SQL injection risks and ensure proper escaping:
```ts
let sql = `
    SELECT ...
    WHERE
        o.office_no = :office_no
        AND o.deletedAt IS NULL
        AND s.deletedAt IS NULL
`;
sequelize.query(sql, {
    replacements: { office_no },
    type: QueryTypes.SELECT,
    transaction: t
});
```

---

### 3. Query in `selectUserInfo` Method
**SQL Logic:**
```ts
let sql = `
    SELECT ...
    WHERE
        u.office_no = $office_no
        AND u.deletedAt IS NULL
`;
```

**Problem Description:**
MySQL 8.0 has deprecated the use of `$` for named parameters in raw queries. This will lead to errors when executing the query.

**Mocked Example:**
```sql
SELECT ... WHERE u.office_no = $office_no; -- using $ for bind parameters
```

**Solution:**
Change the parameter binding syntax to use `:`, which is supported in MySQL 8.0:
```ts
let sql = `
    SELECT ...
    WHERE
        u.office_no = :office_no
        AND u.deletedAt IS NULL
`;
sequelize.query(sql, {
    replacements: {
        office_no: officeNo,
        // other parameters...
    },
    type: QueryTypes.SELECT,
    transaction: tran
});
```

---

### 4. Use of `destroy` Method
**SQL Logic:**
```ts
AttachedFileInfo.destroy({
    where: {
        attached_file_info_no: companyInfo.seal_attached_file_info_no
    }
});
```

**Problem Description:**
In MySQL 8.0, the handling of soft deletes (using `deletedAt`) may require explicit management of soft delete fields.

**Mocked Example:**
```sql
DELETE FROM attached_file_info WHERE attached_file_info_no = 1; -- may not consider soft deletes
```

**Solution:**
Ensure that the `destroy` method respects the soft delete configuration:
```ts
await AttachedFileInfo.destroy({
    where: {
        attached_file_info_no: companyInfo.seal_attached_file_info_no,
        deletedAt: null // ensure it considers only non-deleted records
    }
});
```

---

## Conclusion
The migration from MySQL 5.7 to 8.0 may require updates to SQL queries in the provided TypeScript code. The changes primarily involve ensuring correct data types, using parameter binding for SQL injection prevention, and adhering to new syntax for named parameters. By making these adjustments, the application should function correctly with the updated database version.