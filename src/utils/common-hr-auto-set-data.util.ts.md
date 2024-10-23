# Report on SQL Query Failures after Database Update from MySQL 5.7 to 8.0

## Overview
After upgrading the SQL database from version 5.7 to 8.0, certain SQL queries in the TypeScript code have started to fail. This report identifies the specific issues with the SQL logic and provides recommendations on how to address them.

## Identified Issues

### 1. Use of Parameter Binding with `$` Syntax
#### Problem
In the current code, the parameter binding uses the `$` syntax which is not supported in MySQL 8.0. This syntax was intended to be used for named parameters, but it is not recognized by the MySQL driver.

#### Failing Query
```sql
WHERE
    wt.driver_no = $driverNo
```

#### Solution
Update the parameter binding to use `?` placeholders for positional parameters. The binding should be adjusted accordingly.

#### Updated Query
```ts
let sql = `
    SELECT
        *
    FROM working_time AS wt
    WHERE
        wt.driver_no = ?
        AND wt.work_start_time >= "${ targetDate } 00:00:00" AND wt.work_start_time <= "${ targetDate } 23:59:59"
`;
let bind = [driverNo]; // Use an array for positional parameters
```

### 2. Usage of Double Quotes for String Literals
#### Problem
In MySQL, double quotes are typically used for identifiers (like table or column names) when the ANSI_QUOTES SQL mode is enabled. In contrast, single quotes should be used for string literals.

#### Failing Query
```sql
AND wt.work_start_time >= "${ targetDate } 00:00:00"
```

#### Solution
Change double quotes to single quotes for string literals.

#### Updated Query
```ts
AND wt.work_start_time >= '${ targetDate } 00:00:00' AND wt.work_start_time <= '${ targetDate } 23:59:59'
```

## Final Revised Code
Here’s the updated code with all necessary adjustments:

```ts
import { Transaction } from "sequelize";
import WorkingTime from "../models/working_time.model";
import { sequelize } from "../sequelize";
import { QueryTypes } from "sequelize";

export class CommonHrAutoSetDataUtil {

    // 指定日の出退勤時間帯を取得
    public static getTargetWorkingTime(driverNo: number, targetDate: string, tran: Transaction): Promise<WorkingTime[]> {
        return new Promise((resolve, reject) => {
            let sql = `
                SELECT
                    *
                FROM working_time AS wt
                WHERE
                    wt.driver_no = ?
                    AND wt.work_start_time >= '${ targetDate } 00:00:00' AND wt.work_start_time <= '${ targetDate } 23:59:59'
            `;
            let bind = [driverNo]; // Use an array for positional parameters
            sequelize.query<WorkingTime>(sql, {
                type: QueryTypes.SELECT,
                replacements: bind, // Use replacements for positional parameters
                transaction: tran
            })
            .then(result => { resolve(result); })
            .catch(err => {
                console.trace('ApplicationErrorStackTrace');
                console.dir(err);
                reject(err);                
            });
        });
    }
}
```

## Conclusion
By addressing the identified issues with parameter binding and string literals in SQL queries, the code should now function correctly with MySQL 8.0. It is important to thoroughly test the modified queries to ensure that they perform as expected in the new environment.