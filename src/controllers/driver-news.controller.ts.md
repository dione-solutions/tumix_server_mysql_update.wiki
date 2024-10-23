# Report on SQL Query Failures after MySQL Upgrade from 5.7 to 8.0

## Overview
After upgrading the MySQL database from version 5.7 to 8.0, several SQL queries in the TypeScript code located in `tumix_server\src\controllers\driver-news.controller.ts` have begun to fail. The issues primarily stem from changes in SQL syntax and behavior in MySQL 8.0. Below is a detailed analysis of the failing queries along with suggested fixes.

## Failing Queries and Suggested Fixes

### 1. Access Token Validation Query
**Method:** `DriverDaoUtil.checkAccessToken(accessToken)`

#### Problem:
In MySQL 8.0, the default authentication plugin has changed to `caching_sha2_password`, which may cause compatibility issues with older clients that still expect `mysql_native_password`. If the access token check involves a SQL query that relies on user authentication, the query may fail due to this mismatch.

#### Suggested Fix:
Ensure that the client connecting to the database is using the `mysql_native_password` authentication method. This can be done by updating the user in MySQL:
```sql
ALTER USER 'your_user'@'localhost' IDENTIFIED WITH mysql_native_password BY 'your_password';
```

### 2. Fetching Notices by Term
**Method:** `DriverDaoUtil.getNoticeDriverByTerm(startDate, endDate)`

#### Problem:
If this method involves a query with date comparisons, ensure that the date formats being used are compatible with MySQL 8.0. MySQL 8.0 is stricter about date formats and will throw errors if the formats are not recognized.

#### Suggested Fix:
Ensure that the dates passed to the SQL query are in the correct format (`YYYY-MM-DD` or `YYYY-MM-DD HH:MM:SS`). For example:
```ts
var formattedStartDate = moment(startDate).format('YYYY-MM-DD HH:mm:ss');
var formattedEndDate = moment(endDate).format('YYYY-MM-DD HH:mm:ss');
```
Then pass these formatted dates to the query.

### 3. Counting Old Notices
**Method:** `DriverDaoUtil.countOldNoticeDriver(startDate)`

#### Problem:
If this method uses a query to count records based on a date, similar to the previous method, ensure that date comparisons are done correctly.

#### Suggested Fix:
Again, format the `startDate` as previously mentioned. Here’s how you might update the call:
```ts
var formattedStartDate = moment(startDate).format('YYYY-MM-DD HH:mm:ss');
var oldCount = await DriverDaoUtil.countOldNoticeDriver(formattedStartDate);
```

### 4. General SQL Syntax Changes
There may be other SQL queries within the `DriverDaoUtil` that need to be reviewed. MySQL 8.0 introduced several changes that may affect the syntax, especially regarding reserved keywords and stricter syntax rules.

#### Suggested Fix:
- Review all SQL queries for the use of reserved keywords. If any identifiers (table names, column names) conflict with reserved keywords, enclose them in backticks.
- Update any deprecated functions or features.

### Mocked Example for Date Handling
Here’s a mocked example of how to handle date formatting, assuming `moment.js` is available in the project:

```ts
import moment from 'moment';

private async someDatabaseCall(startDate: string, endDate: string) {
    const formattedStartDate = moment(startDate).format('YYYY-MM-DD HH:mm:ss');
    const formattedEndDate = moment(endDate).format('YYYY-MM-DD HH:mm:ss');

    const query = `SELECT * FROM notices WHERE open_datetime BETWEEN '${formattedStartDate}' AND '${formattedEndDate}'`;
    return await this.database.execute(query);
}
```

## Conclusion
The upgrade from MySQL 5.7 to 8.0 has introduced several compatibility issues that need to be addressed in the code. By updating the client authentication, ensuring proper date formats, and reviewing all SQL queries for syntax compliance, these issues can be resolved. Testing should be conducted after making these changes to ensure that all functionalities work as expected.