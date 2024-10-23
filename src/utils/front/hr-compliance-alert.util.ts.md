# Report on SQL Query Failures After MySQL Upgrade from 5.7 to 8.0

## Overview
After upgrading from MySQL 5.7 to 8.0, some queries in the provided TypeScript code have started to fail. The primary issues stem from changes in how MySQL handles certain SQL syntax, particularly with respect to variable binding, reserved keywords, and stricter SQL modes. Below are the identified problematic queries along with their suggested fixes.

---

## 1. Failing Queries

### 1.1. Query in `getComplianceAlert`
```sql
LEFT JOIN improvement_standards ims
ON ims.driver_no = d.driver_no
AND ims.office_no = $office_no
AND ims.driving_date = $driving_date
```
#### **Problem**
MySQL 8.0 enforces stricter rules regarding variable binding. The use of `$variable` syntax is outdated. It should be replaced with named parameters.

#### **Fix**
Change `$office_no` and `$driving_date` to `:office_no` and `:driving_date`.

#### **Updated Query**
```sql
LEFT JOIN improvement_standards ims
ON ims.driver_no = d.driver_no
AND ims.office_no = :office_no
AND ims.driving_date = :driving_date
```

---

### 1.2. Query in `insertComplianceAlert`
```sql
VALUES
( $driving_no,
  $office_no,
  $driver_no,
  ...
)
```
#### **Problem**
Similar to the previous query, the `$variable` syntax is no longer supported in MySQL 8.0. 

#### **Fix**
Update the variable binding to use `:variable` syntax.

#### **Updated Query**
```sql
VALUES
( :driving_no,
  :office_no,
  :driver_no,
  ...
)
```

---

### 1.3. Query in `deleteComplianceAlert`
```sql
WHERE
    driving_no = $driving_no
    AND office_no = $office_no
    AND driver_no = $driver_no
```
#### **Problem**
The same issue with variable binding applies here.

#### **Fix**
Change to the `:variable` syntax.

#### **Updated Query**
```sql
WHERE
    driving_no = :driving_no
    AND office_no = :office_no
    AND driver_no = :driver_no
```

---

### 1.4. Query in `selectLaborResulationsForOffice`
```sql
WHERE
    d.office_no = $office_no
    AND d.deletedAt IS NULL
```
#### **Problem**
Again, the `$variable` syntax is outdated.

#### **Fix**
Switch to the `:variable` syntax.

#### **Updated Query**
```sql
WHERE
    d.office_no = :office_no
    AND d.deletedAt IS NULL
```

---

### 1.5. Query in `selectComplianceAlert`
```sql
WHERE
    ca.office_no = :office_no
    ${whereConditions.join(' ')}
```
#### **Problem**
While this query uses the correct `:variable` syntax, ensure that all conditions added from `whereConditions` also use the correct parameter syntax.

#### **Fix**
No change needed for the existing `:office_no`, but ensure all conditions added are compatible with the new syntax.

---

## Conclusion
The primary issue with the SQL queries after the upgrade to MySQL 8.0 revolves around the outdated variable binding syntax. All instances of `$variable` should be replaced with `:variable`. 

### Example of Complete Updated Query in `getComplianceAlert`
```ts
const sql = `
    SELECT
        d.sei driver_sei,
        d.mei driver_mei,
        d.tel driver_tel,
        cas.alert_type alert_type,
        cas.value_time value_time,
        cas.value_num value_num,
        ims.continuous_workdays continuous_workdays
    FROM compliance_alert_setting cas
        INNER JOIN labor_regulations lr
           ON cas.labor_regulations_no = lr.labor_regulations_no
        INNER JOIN driver d
           ON d.labor_regulations_no = lr.labor_regulations_no
        INNER JOIN compliance_alert_destination cad
           ON cad.labor_regulations_no = lr.labor_regulations_no
           AND cad.alert_type = cas.alert_type
        LEFT JOIN improvement_standards ims
           ON ims.driver_no = d.driver_no
           AND ims.office_no = :office_no
           AND ims.driving_date = :driving_date
    WHERE
        d.office_no = :office_no
        AND d.driver_no = :driver_no
        AND d.deletedAt IS NULL
        AND lr.office_no = :office_no
        AND cad.notification_setting = 1;
`;
```

By making these changes, the SQL queries should function correctly with MySQL 8.0.