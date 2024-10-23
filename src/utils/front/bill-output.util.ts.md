# SQL Query Migration Report for TypeScript Code

## Overview

This report identifies the SQL queries in the provided TypeScript code that are failing due to the upgrade from MySQL 5.7 to MySQL 8.0. The main issues arise from deprecated syntax and changes in default behavior in MySQL 8.0. The following sections detail the specific problems and their solutions.

## Issues Identified

### 1. Missing Comma in SELECT Query

**Problem:**
In the `select` method, there is a missing comma before `updated_user_no`. This will cause a syntax error when executing the SQL query.

**Current Code:**
```sql
SELECT
    bill_output_no,
    supplier_no,
    bill_type,
    bill_date,
    file_output_datetime,
    mail_output_datetime,
    csv_output_datetime,
    created_office_no,
    created_user_no
    updated_user_no, -- Missing comma here
    createdAt,
    updatedAt,
    deletedAt
FROM
    bill_output
```

**Fixed Code:**
```sql
SELECT
    bill_output_no,
    supplier_no,
    bill_type,
    bill_date,
    file_output_datetime,
    mail_output_datetime,
    csv_output_datetime,
    created_office_no,
    created_user_no,
    updated_user_no, -- Comma added
    createdAt,
    updatedAt,
    deletedAt
FROM
    bill_output
```

### 2. Use of Positional Placeholders

**Problem:**
In MySQL 8.0, the use of positional placeholders (`$variable`) is not supported. Instead, named placeholders must be used with the `:variable` syntax.

**Current Code:**
```sql
WHERE
    supplier_no = $supplier_no
    AND
    bill_type = $bill_type
    AND
    bill_date = $bill_date
```

**Fixed Code:**
```sql
WHERE
    supplier_no = :supplier_no
    AND
    bill_type = :bill_type
    AND
    bill_date = :bill_date
```

### 3. Handling of `ON DUPLICATE KEY UPDATE`

**Problem:**
The `ON DUPLICATE KEY UPDATE` section of the `insertOrUpdate` method has issues with missing commas and incorrect syntax when updating multiple fields.

**Current Code:**
```sql
ON DUPLICATE KEY UPDATE
    updated_user_no = $updated_user_no,
    updatedAt = now(),
```

**Fixed Code:**
```sql
ON DUPLICATE KEY UPDATE
    updated_user_no = :updated_user_no,
    updatedAt = NOW(), -- Use NOW() instead of now()
```

### 4. SQL Injection Prevention

**Problem:**
Ensure that any user input is properly sanitized to prevent SQL injection. This is more of a best practice but is crucial especially after upgrading to a newer version of a database.

**Fixed Code:**
Make sure to always use named parameters and avoid string concatenation for user inputs.

## Updated Code Snippet

Here is the updated version of the `BillOutputUtil` class with the fixes applied:

```ts
import { sequelize } from "../../sequelize";
const { QueryTypes } = require('sequelize');

export class BillOutputUtil {
    constructor() { }

    public static select(supplier_no: number, bill_type: number, bill_date: string): Promise<any> {
        return new Promise((resolve, reject) => {
            var sql = `
            SELECT
                bill_output_no,
                supplier_no,
                bill_type,
                bill_date,
                file_output_datetime,
                mail_output_datetime,
                csv_output_datetime,
                created_office_no,
                created_user_no,
                updated_user_no,
                createdAt,
                updatedAt,
                deletedAt
            FROM
                bill_output
            WHERE
                supplier_no = :supplier_no
                AND
                bill_type = :bill_type
                AND
                bill_date = :bill_date
           `;

            sequelize.query(sql, {
                type: QueryTypes.SELECT,
                bind: {
                    supplier_no: supplier_no,
                    bill_type: bill_type,
                    bill_date: bill_date
                }
            })
            .then(result => {
                resolve(result)
            })
            .catch(err => {
                console.trace('ApplicationErrorStackTrace');
                console.dir(err);
                reject(err);
            })
        })
    }

    public static insertOrUpdate(supplier_no: number, bill_type: number, bill_date: string, file_output_datetime: string | null, mail_output_datetime: string | null, csv_output_datetime: string | null, created_office_no: number, created_user_no: number, updated_user_no: number, createdAt: string, updatedAt: string, bill_output_cancel: boolean | null): Promise<any> {
        return new Promise((resolve, reject) => {
            let sql = `
            INSERT INTO bill_output(
                supplier_no,
                bill_type,
                bill_date,
                file_output_datetime,
                mail_output_datetime,
                csv_output_datetime,
                created_office_no,
                created_user_no,
                updated_user_no,
                createdAt,
                updatedAt
            )
            VALUES(
                :supplier_no,
                :bill_type,
                :bill_date,
                :file_output_datetime,
                :mail_output_datetime,
                :csv_output_datetime,
                :created_office_no,
                :created_user_no,
                :updated_user_no,
                :createdAt,
                :updatedAt
            )
            ON DUPLICATE KEY UPDATE
                updated_user_no = :updated_user_no,
                updatedAt = NOW(),
           `;

           if (bill_output_cancel) {
            sql += `
                file_output_datetime = null,
                mail_output_datetime = null,
                csv_output_datetime = null
            `;
            } else {
                if (file_output_datetime != null) {
                    sql += `file_output_datetime = :file_output_datetime,`;
                }

                if (mail_output_datetime != null) {
                    sql += `mail_output_datetime = :mail_output_datetime,`;
                }

                if (csv_output_datetime != null) {
                    sql += `csv_output_datetime = :csv_output_datetime,`;
                }
            }

            sequelize.query(sql, {
                type: QueryTypes.INSERT,
                bind: {
                    supplier_no: supplier_no,
                    bill_type: bill_type,
                    bill_date: bill_date,
                    file_output_datetime: file_output_datetime,
                    mail_output_datetime: mail_output_datetime,
                    csv_output_datetime: csv_output_datetime,
                    created_office_no: created_office_no,
                    created_user_no: created_user_no,
                    updated_user_no: updated_user_no,
                    createdAt: createdAt,
                    updatedAt: updatedAt
                }
            })
            .then(result => {
                resolve(result)
            })
            .catch(err => {
                console.trace('ApplicationErrorStackTrace');
                console.dir(err);
                reject(err);
            })
        })
    }
}
```

## Conclusion

The above modifications address the issues caused by the upgrade to MySQL 8.0. It is important to test the updated queries thoroughly to ensure they function correctly in the new environment. Additionally, consider reviewing other parts of the code for similar issues related to SQL syntax and best practices.