# SQL Query Migration Report for ComplianceInfoTypeUtil

## Overview
This report outlines the changes required to migrate SQL queries in the `ComplianceInfoTypeUtil` class after the upgrade from MySQL version 5.7 to 8.0. The upgrade may introduce changes in SQL syntax, reserved keywords, and behavior of certain functions.

### Identified Issues and Fixes

#### 1. **Direct SQL Queries with Backticks**
**Issue**: MySQL 8.0 has made changes to how string literals are handled, especially when using backticks for identifiers. The use of double quotes for string literals (e.g., `cit.setting_key = "EMPLOYEE_GROUP"`) can lead to issues depending on the SQL mode.

**Current Query**:
```sql
AND cit.setting_key = "EMPLOYEE_GROUP"
```

**Proposed Fix**:
Use single quotes for string literals instead of double quotes.
```sql
AND cit.setting_key = 'EMPLOYEE_GROUP'
```

#### 2. **Use of `NOW()` Function**
**Issue**: The `NOW()` function should work correctly, but its behavior can be affected by SQL modes that enforce strictness. It is advisable to use `CURRENT_TIMESTAMP` for clarity and compatibility.

**Current Query**:
```sql
NOW()
```

**Proposed Fix**:
Replace `NOW()` with `CURRENT_TIMESTAMP`.
```sql
CURRENT_TIMESTAMP
```

#### 3. **Use of `$` Bindings**
**Issue**: The use of `$` for binding variables is not standard in Sequelize. Instead, named bindings should be used.

**Current Query**:
```sql
INSERT INTO compliance_info_type (
  office_no,
  ...
) SELECT
  $office_no,
  ...
```

**Proposed Fix**:
Change `$` bindings to use named replacements.
```sql
INSERT INTO compliance_info_type (
  office_no,
  ...
) SELECT
  :office_no,
  ...
```

#### 4. **`MAX(sort_no) + 1` Calculation**
**Issue**: The behavior of `MAX()` can change if there are no rows returned, which might lead to unexpected results. It’s better to handle this in application logic.

**Current Query**:
```sql
MAX(sort_no) + 1
```

**Proposed Fix**:
Use a subquery or separate logic to ensure that the value is calculated correctly.
```sql
(SELECT COALESCE(MAX(sort_no), 0) + 1 FROM compliance_info_type WHERE office_no = :office_no AND setting_key = :setting_key AND setting_value = :setting_value AND deletedAt IS NULL)
```

### Updated Code Example
Here’s how the `add` method would be updated based on the above suggestions:

```ts
public static add(officeNo: number, settingKey: string, settingValue: string, contents: string, userNo: number, tran: Transaction): Promise<any> {
  return new Promise((resolve, reject) => {
    const sql = `
      INSERT INTO compliance_info_type (
        office_no,
        setting_key,
        setting_value,
        contents,
        sort_no,
        created_user_no,
        updated_user_no,
        createdAt,
        updatedAt
      )
      SELECT
        :office_no,
        :setting_key,
        :setting_value,
        :contents,
        (SELECT COALESCE(MAX(sort_no), 0) + 1 FROM compliance_info_type WHERE office_no = :office_no AND setting_key = :setting_key AND setting_value = :setting_value AND deletedAt IS NULL),
        :user_no,
        :user_no,
        CURRENT_TIMESTAMP,
        CURRENT_TIMESTAMP
      FROM
        compliance_info_type
      WHERE
        office_no = :office_no
        AND setting_key = :setting_key
        AND setting_value = :setting_value
        AND deletedAt IS NULL
      ;
    `;
    sequelize.query(sql, {
      replacements: {
        office_no : officeNo,
        setting_key: settingKey,
        setting_value: settingValue,
        contents: contents,
        user_no: userNo,
      },
      type: QueryTypes.INSERT,
      transaction: tran,
    }).then(result => {
      return resolve(result);
    }).catch(err => {
      console.trace('ApplicationErrorStackTrace');
      console.dir(err);
      return reject(err);
    })
  })
}
```

### Conclusion
The migration from MySQL 5.7 to 8.0 necessitates careful review and updates to SQL queries to ensure compatibility. The identified issues and proposed fixes should enhance the reliability and correctness of the `ComplianceInfoTypeUtil` class.