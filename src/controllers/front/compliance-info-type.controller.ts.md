# SQL Migration Report: ComplianceInfoTypeController

## Overview
This report identifies SQL queries within the `ComplianceInfoTypeController` class that are likely failing due to the migration from MySQL version 5.7 to 8.0. The changes in MySQL 8.0 introduce stricter SQL syntax requirements and deprecate certain behaviors that were allowed in earlier versions, which can lead to compatibility issues.

## Identified Issues

### 1. Use of `order` in Sequelize Queries

#### Problem
In Sequelize, the `order` property is being passed as an array of strings, which may not be compatible with the stricter parsing in MySQL 8.0. 

#### Example of Failing Code
```ts
const general_setting = await GeneralSetting.findAll({ where: { setting_type: 'COMPLIANCE_INFO_TYPE' }, order: ['setting_sort'], transaction: tran });
const compliance_info = await ComplianceInfoType.findAll({ where: { office_no: session.office_no }, order: ['sort_no'], transaction: tran });
```

#### Suggested Update
The `order` property should be formatted as an array of arrays, where each inner array contains the field name and the sort direction (e.g., 'ASC' or 'DESC').

#### Updated Code
```ts
const general_setting = await GeneralSetting.findAll({ where: { setting_type: 'COMPLIANCE_INFO_TYPE' }, order: [['setting_sort', 'ASC']], transaction: tran });
const compliance_info = await ComplianceInfoType.findAll({ where: { office_no: session.office_no }, order: [['sort_no', 'ASC']], transaction: tran });
```

### 2. Implicit `NULL` Comparisons

#### Problem
MySQL 8.0 enforces stricter rules regarding comparisons with `NULL`. If any of the fields being compared can be `NULL`, the results may not be as expected.

#### Example of Failing Code
```ts
const compliance = compliance_info.filter(c => (c.setting_key == gs.setting_key && c.setting_value == gs.setting_value));
```

#### Suggested Update
Use explicit checks for `NULL` values to avoid unexpected behavior.

#### Updated Code
```ts
const compliance = compliance_info.filter(c => 
    (c.setting_key != null && c.setting_key === gs.setting_key) && 
    (c.setting_value != null && c.setting_value === gs.setting_value)
);
```

### 3. Use of `var` for Variable Declaration

#### Problem
While not directly related to SQL, using `var` can lead to scope issues and unexpected behavior in JavaScript. This can complicate debugging if SQL queries fail.

#### Suggested Update
Change all `var` declarations to `let` or `const` to ensure proper scoping.

#### Updated Code Example
```ts
let rdata: any;
if (command === "list") {
    rdata = await this.list(tran, req.user);                    
} else if (command === "info") {
    rdata = await this.info(tran, req.user, parseData);
} else if (command === "submit") {
    rdata = await this.submit(tran, req.user, parseData);
}
```

### 4. Handling Transaction Rollbacks

#### Problem
While the transaction rollback mechanism is implemented, MySQL 8.0 may require explicit handling of certain issues that could lead to uncommitted transactions.

#### Suggested Update
Ensure that all database operations are properly wrapped in try-catch blocks and that any exceptions are handled to prevent uncommitted transactions.

#### Updated Code
No specific code change is necessary, but ensure all database operations are wrapped in try-catch as already seen in the current implementation.

## Conclusion
The migration from MySQL 5.7 to 8.0 requires careful updates to the SQL queries and JavaScript code in the `ComplianceInfoTypeController` class. By addressing the identified issues, we can ensure compatibility with the new MySQL version and maintain the desired functionality of the application. 

Please review the suggested code updates and implement them to resolve the identified issues.