# Introduction
In items 1 and 2 below, there is a more detailed explanation of the errors encountered when upgrading the database version.
In item 3, there is a list of the errors observed (and already fixed) during the testing process of the application in the sandbox environment.

In the image below, you can see the complete history of changes made to the sandbox branch.
![image.png](/.attachments/image-23c5d5b6-d3f9-495f-919f-e4af5c0600c3.png)

As shown in the figure, three blocks of changes are identified: original changes (in 3 squashes of commits), reverted changes (detailed in item 3 of this report), and added changes (the point where the update was not yet applied).

# Topics
- 1 - [Reported issues ('NULL' and null)](#reported-issues)
- 2 - [Unreported issues (mysql_stmt_execute)](#unreported-issues)
- 3 - [Improper changes](#improper-changes)

## Reported issues

### - 'NULL' and null
The identified error is caused by the use of 'NULL', which is recognized by MySQL 8 as a string rather than a null value, as it was later replaced. 
The error is represented below:

![image.png](/.attachments/image-9583181b-4fac-4639-8ce2-a65e98fdfe39.png)
Figure: Log of the error occurring with the date format.

The error was fixed according to the image below:
![image.png](/.attachments/image-09fe0485-9b7b-46dd-b9ff-663dc2b6195f.png)

The locations where this 'NULL' error occurs are:
- [supplier utils](./src/utils/front/supplier.util.ts.md)
- [auth controller](./src/controllers/authenticate.controller.ts.md)

To solve these cases, we modified the queries as shown in the example in the image below.
![image.png](/.attachments/image-c4cb283c-417f-4156-9a2b-ebbd03d9437e.png)
Figure: Example of query update.

### Why did the error occur after the version change?

The change observed when upgrading from MySQL 5 to MySQL 8, where 'NULL' stopped working, is related to how MySQL handles strings and literal NULL values.

'NULL': When you use 'NULL' (with quotes), you are passing a string with the value 'NULL'. This is treated like any other string, such as 'abc' or '123'. In other words, 'NULL' is not the null value, but a literal string containing the word NULL.
NULL: When you use NULL (without quotes), you are using the null value, which represents the absence of a value, used in databases to indicate the lack of a valid or assigned entry in a column.

#### Change in MySQL 8:

In MySQL 8, the development team made several improvements to the SQL parser and data type checking to increase compatibility with the SQL standard and improve data accuracy. One of these changes is stricter handling of comparisons with NULL.
Comparing a column to 'NULL' (the string) can now be considered an error, because comparisons between values of different types, such as a string and a NULL value, are treated more strictly.

Previously, in MySQL 5, the database might accept the string 'NULL' and interpret it more permissively, but this could lead to unwanted behavior. With the update, MySQL is being more explicit, expecting the real NULL value instead of accepting a literal string.

#### Why doesn't 'NULL' work anymore?

When 'NULL' was used in MySQL 5, it was treated as the string 'NULL', which may not have caused an error, but it did not represent the real NULL value. In MySQL 8, the correct comparison to check if a value is null or not should be done with NULL (without quotes). This change reinforces the correct use of the null value according to SQL specifications.

#### Example of the difference:

MySQL 5 (more permissive):

`SELECT * FROM table WHERE column != 'NULL';`

Here, MySQL could "understand" 'NULL' as the null value incorrectly and could work depending on the context.

MySQL 8 (more strict):

`SELECT * FROM table WHERE column IS NOT NULL;`

Now, the correct comparison should use the NULL value, and using 'NULL' (the string) would generate unexpected behavior or even an error.

## Unreported issues

### - mysql_stmt_execute

#### Problem Summary: 
During the migration of the system to MySQL 8, we detected an error related to how certain parameters were being passed in queries to the database. MySQL 8 imposed new, stricter rules, which brought to light some inconsistencies in how the old code interacts with the database.

The identified error is represented in the image below.

![image.png](/.attachments/image-6c8eedfa-6dd3-49b2-888a-27c7d5504f05.png)
Figure: Log of the error occurring with the original code running on MySQL 8.

#### What caused the error:

#### Queries with LIMIT and OFFSET:
 These are commands we use to control how many results are returned and from what point. In MySQL 8, if not passed properly (as strings instead of numbers), execution fails. This is exactly what is happening.
#### Stricter parameters in MySQL 8: 
When we migrated to this version, MySQL started checking more thoroughly the data types we pass, which didn't happen as rigorously in previous versions.

You can read more about this issue in the following links:
- https://github.com/sidorares/node-mysql2/issues/1239
- https://github.com/DanForys/ts-query-model/pull/38
- https://github.com/vlasky/node-mysql2/commit/0357a637649d03b6c051f11fc317aca87d4cf4f9

#### Applied Solution: 
To resolve this, we made two main adjustments:

###Adjustment of LIMIT and OFFSET values:
We converted LIMIT and OFFSET values to strings instead of numbers. This is necessary to avoid errors that may arise due to type incompatibility when these values are passed directly in SQL queries. The conversion to string ensures that SQL interprets the parameters correctly, preventing potential failures.

####Replacement of bind with replacements in Sequelize:
Now, the use of replacements has been expanded to all cases where LIMIT and OFFSET are used in queries. Although bind also allows passing parameters, the replacement with replacements is essential for several reasons:

Greater Control and Security: Replacements offer much stricter control over parameter passing, helping to prevent serious vulnerabilities like SQL Injection, which can allow malicious users to manipulate or attack the database.

Consistency and Clarity: With replacements, you pass parameters directly to queries with clear names, ensuring that the correct variables are used in the expected places within the query. This reduces the risk of errors such as:

 - Incorrect parameter passing (like when LIMIT and OFFSET values are out of order or don't match).
 - Parameter count errors (like when the query expects more or fewer values than what is passed).
 - Compatibility with LIMIT and OFFSET: Bind can cause compatibility issues, especially with commands like LIMIT and OFFSET, which require precise manipulation of types and query structure. Replacements handle these cases better, avoiding errors due to incorrect value passing.

####Why is the change necessary:
LIMIT and OFFSET are critical parameters for pagination and controlling data returned from a query. When passed directly as numbers without proper handling, errors may occur due to the difference in types expected by SQL. Additionally, using bind can lead to problems in how parameters are associated with the query, especially in cases with multiple parameters, increasing the risk of errors and query failures. By using replacements, we ensure that the parameters are passed correctly and securely.

####Modified Files:
The modification was applied to the following files to ensure consistency in the use of replacements in all queries involving LIMIT and OFFSET:

- [analysis-trade/list](./src/controllers/front/analysis-trade-list.controller.ts.md)
- [driver-file/list](./src/controllers/front/driver-file-list.controller.ts.md)
- [driver-trouble/list](./src/controllers/front/driver-trouble.controller.ts.md)
- [external-file-upload](./src/controllers/front/external-file-upload.controller.ts.md)
- [cargo-negotiation-list/list](./src/controllers/front/cargo-negotiation-list.controller.ts.md)
- [cargo-follow-offer-list/list](./src/controllers/front/cargo-follow-offer-list.controller.ts.md)
- [truck-negotiation-list/list](./src/controllers/front/truck-negotiation-list.controller.ts.md)
- [truck-follow-offer-list/list](./src/controllers/front/truck-follow-offer-list.controller.ts.md)

With these changes, all queries using LIMIT and OFFSET are now protected and optimized, preventing type errors and ensuring security against SQL Injection.
#### Solution Benefits:

#### Security: 
The use of 'replacements' makes the system more secure against SQL injection attacks, which can compromise the database.
#### Fewer future errors: 
With the correct data type and best practices applied, errors like this become less likely.

####For more information about replacements and bind, see the Sequelize documentation at https://sequelize.org/docs/v7/querying/raw-queries/#replacements.

## Improper changes

- config/default.json
In the example below, a configuration change was made that altered the return format of dates in the application. Due to this change, some validations started to fail, and the configs in the figure below had to be reverted.

![image.png](/.attachments/image-6e7a153a-7aed-44f4-be4e-c99295dc8e6f.png)
Figure: The sequelize dialectOptions configuration was updated. It had to be reverted because it caused a change in the date format returned by the application.

- drive-rec.base.util
In the image below, a "default" return from a route was changed. This change was likely accidental, as it has no relation to the database version update.
The code in the figure below was reverted.

![image.png](/.attachments/image-57ceb2c1-4b06-4220-9160-ca18f8fe3a4c.png)
Figure: The default return from a route was changed to an empty object. It had to be reverted to a null value.