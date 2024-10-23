# Report on SQL Queries Failing due to MySQL Update from 5.7 to 8.0

## Overview
After updating the SQL database from version 5.7 to 8.0, several queries in the `tariff-master.util.ts` file are encountering issues. This report identifies the failing SQL segments and provides solutions for updating them to be compatible with MySQL 8.0.

## Failing Queries and Solutions

### 1. **Query in `select` Method**
```ts
const sql = `
    select 
        tariff_no,
        tariff_info_no,
        office_no,
        axis1_value1,
        axis1_value2,
        axis2_value1,
        axis2_value2,
        tariff_amount
    from 
        tariff_master
    where 
        tariff_info_no = $tariff_info_no
        and office_no = $officeNo
        and deletedAt is null
`;
```

#### **Problem**
MySQL 8.0 has deprecated the use of the `$` symbol for binding parameters in SQL queries. This syntax is no longer valid.

#### **Solution**
Update the query to use positional placeholders `?` or named parameters. Here’s how to do it:

```ts
const sql = `
    select 
        tariff_no,
        tariff_info_no,
        office_no,
        axis1_value1,
        axis1_value2,
        axis2_value1,
        axis2_value2,
        tariff_amount
    from 
        tariff_master
    where 
        tariff_info_no = ?
        and office_no = ?
        and deletedAt is null
`;

sequelize.query(sql, {
    type: QueryTypes.SELECT,
    replacements: [tariff_info_no, officeNo]
});
```

### 2. **Query in `update` Method**
```ts
TariffMaster.update(values, {
    where: {
        tariff_no: tariff_no,
    },
    transaction: t
});
```

#### **Problem**
No direct SQL issues are present here, but it is important to ensure that the `tariff_no` field is indexed, as MySQL 8.0 has improved performance with indexed queries.

#### **Solution**
Ensure that the `tariff_no` column is indexed, which can be done via the following SQL command:

```sql
CREATE INDEX idx_tariff_no ON tariff_master(tariff_no);
```

### 3. **Query in `delete` Method**
```ts
TariffMaster.destroy({
    where: {
        tariff_no: tariff_no,
    },
    transaction: t
});
```

#### **Problem**
Similar to the `update` method, ensure that the `tariff_no` is indexed for better performance in delete operations.

#### **Solution**
As mentioned previously, ensure the index exists:

```sql
CREATE INDEX idx_tariff_no ON tariff_master(tariff_no);
```

### 4. **Query in `deleteByTariffInfoNo` Method**
```ts
TariffMaster.destroy({
    where: {
        tariff_info_no: tariff_info_no,
    },
    transaction: t
});
```

#### **Problem**
Again, ensure that `tariff_info_no` is indexed for efficient deletion.

#### **Solution**
Create an index if it doesn't already exist:

```sql
CREATE INDEX idx_tariff_info_no ON tariff_master(tariff_info_no);
```

### 5. **Query in `selectByOfficeNo` Method**
```ts
TariffMaster.findAll({
    where: {
        office_no : officeNo
    }
});
```

#### **Problem**
While the query itself is valid, it’s crucial to ensure that `office_no` is indexed to optimize the search operation.

#### **Solution**
Create an index:

```sql
CREATE INDEX idx_office_no ON tariff_master(office_no);
```

## Conclusion
The primary issue with the queries in the `tariff-master.util.ts` file arises from the use of deprecated SQL syntax for parameter binding. The recommended changes involve using `?` placeholders and ensuring that relevant columns are indexed for performance optimization. These updates should resolve the compatibility issues with MySQL 8.0.