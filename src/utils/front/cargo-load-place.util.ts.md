# SQL Query Update Report for MySQL 8.0 Compatibility

## Overview

The provided TypeScript code interacts with a MySQL database using Sequelize. After the database was upgraded from version 5.7 to version 8.0, certain SQL queries may fail due to changes in SQL syntax or behavior. This report identifies the failing SQL queries and provides solutions to update them for compatibility with MySQL 8.0.

## Identified Issues

### 1. Use of `$variable` Syntax

**Problem Description:**
In the SQL queries, the `$variable` syntax is used to bind parameters. This syntax is not supported in MySQL 8.0 and can lead to errors during execution.

**Example of the Failing Query:**
```sql
select
  c.load_date
from
  cargo_load_place c
where
  c.cargo_no =  $cargo_no 
and c.load_place_type = 1 
order by
  load_sort_no asc
limit 1
```

**Proposed Update:**
Replace the `$variable` syntax with a positional placeholder (`?`) or named placeholder syntax supported by Sequelize.

**Updated Query:**
```ts
const sql = ` 
select
  c.load_date
from
  cargo_load_place c
where
  c.cargo_no = ? 
and c.load_place_type = 1 
order by
  load_sort_no asc
limit 1
` ;
```

### 2. Binding Parameters

**Problem Description:**
The binding method for parameters should be updated to align with Sequelize's expected format. The `bind` object should be replaced with an array of parameters when using positional placeholders.

**Example of the Failing Binding:**
```ts
sequelize.query(sql, {
  type: QueryTypes.SELECT,
  bind: {
    cargo_no: cargoNo
  }
})
```

**Proposed Update:**
Use an array to pass the parameters directly.

**Updated Binding:**
```ts
sequelize.query(sql, {
  type: QueryTypes.SELECT,
  replacements: [cargoNo]
})
```

## Updated Code Snippet

Here is the updated code for both methods in the `CargoLoadPlaceUtil` class:

```ts
import { sequelize } from "../../sequelize";
const { QueryTypes } = require('sequelize');

export class CargoLoadPlaceUtil {
  // 最初の積日取得
  public static findFirstLoadDay(
    cargoNo: number
  ): Promise<any> {
    return new Promise((resolve, reject) => {
      const sql = ` 
      select
        c.load_date
      from
        cargo_load_place c
      where
        c.cargo_no = ? 
      and c.load_place_type = 1 
      order by
        load_sort_no asc
      limit 1
      ` ;
      sequelize.query(sql, {
        type: QueryTypes.SELECT,
        replacements: [cargoNo]
      })
        .then(result => {
          resolve(result)
        })
        .catch(err => {
          console.trace('ApplicationErrorStackTrace');
          console.dir(err);
          reject(err);
        })
    });
  }

  // 最新卸日取得
  public static findLatestPlaceDay(
    cargoNo: number
  ): Promise<any> {
    return new Promise((resolve, reject) => {
      const sql = ` 
      select
        c.load_date
      from
        cargo_load_place c
      where
        c.cargo_no = ? 
      and c.load_place_type = 2 
      order by
        load_sort_no desc
      limit 1
      ` ;
      sequelize.query(sql, {
        type: QueryTypes.SELECT,
        replacements: [cargoNo]
      })
        .then(result => {
          resolve(result)
        })
        .catch(err => {
          console.trace('ApplicationErrorStackTrace');
          console.dir(err);
          reject(err);
        })
    });
  }
}
```

## Conclusion

By updating the SQL syntax and parameter binding methods, the queries should now be compatible with MySQL 8.0. It is essential to thoroughly test the updated code to ensure that the queries return the expected results and to monitor for any additional changes required due to the database upgrade.