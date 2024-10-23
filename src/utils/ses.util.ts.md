# Report on SQL Query Failures After MySQL Upgrade from 5.7 to 8.0

## Overview

The upgrade from MySQL version 5.7 to 8.0 introduces several changes that may affect existing SQL queries. This report identifies the segments of the TypeScript code that are likely to fail due to these changes, provides a description of the problems, and offers suggestions for how to update the queries to work with the new database version.

### 1. **Use of `findAll` Method in `isBounceMailAddress`**

#### Problem:
The following line in the `isBounceMailAddress` method:
```typescript
const result = await BounceMailRecord.findAll({ where: { mail_address: mailAddress } });
```
In MySQL 8.0, certain default behaviors related to SQL modes and reserved keywords may lead to unexpected results or errors. If `mail_address` is a reserved keyword or if the SQL mode is set to be stricter, this could cause issues.

#### Suggested Update:
Wrap the column name `mail_address` in backticks to avoid conflicts with reserved keywords:
```typescript
const result = await BounceMailRecord.findAll({ where: { `mail_address`: mailAddress } });
```

### 2. **Handling of `Promise` in `sleep` Method**

#### Problem:
The `sleep` method uses a `Promise` constructor with an `async` function. This is not necessary and may lead to unhandled promise rejections in newer versions of JavaScript and Node.js due to stricter handling of promises.

#### Suggested Update:
Change the `sleep` method to return a simple promise:
```typescript
private async sleep(msec: number) {
    return new Promise(resolve => setTimeout(resolve, msec));
}
```

### 3. **Changes to `AWS SDK` SES Configuration**

#### Problem:
The code updates the AWS SDK configuration multiple times, which may lead to issues in how the configurations are applied in MySQL 8.0. This could cause incorrect SES configurations if the database connection is not properly established or if the configurations are asynchronously updated.

#### Suggested Update:
Ensure that the AWS configuration is set once in the constructor and not repeatedly in each method:
```typescript
private constructor() {
    this.awsSesConfig = config.awsSesConfig;
    this.AWS.config.update(this.awsSesConfig.config); // Set once
    this.elb = new this.AWS.ELBv2();
    this.ses = new this.AWS.SES();
}
```

### 4. **Potential Issues with `async/await` in Callbacks**

#### Problem:
The `updateScaleCount` method contains a callback function that uses `this` but does not bind it correctly. This can lead to issues with the context of `this`, especially in newer JavaScript environments.

#### Suggested Update:
Refactor the callback to use arrow functions or bind `this` explicitly:
```typescript
await this.elb.describeTargetHealth(params, (err, data) => {
    if (err) {
        // Handle error
    } else {
        // Handle success
    }
});
```
Or use an arrow function:
```typescript
await this.elb.describeTargetHealth(params, (err, data) => {
    if (err) {
        // Handle error
    } else {
        // Handle success
    }
});
```

### 5. **Changes in SQL Modes and Strictness**

#### Problem:
MySQL 8.0 introduces stricter SQL modes which may affect how null values and empty strings are handled. The following lines in the `mailSendAdvance` method:
```typescript
data.ccAddresses = await this.excludeBounceAddress(data.ccAddresses);
data.bccAddresses = await this.excludeBounceAddress(data.bccAddresses);
```
If `data.ccAddresses` or `data.bccAddresses` are `null` or contain empty strings, this could lead to issues in queries.

#### Suggested Update:
Ensure that these arrays are initialized properly:
```typescript
data.ccAddresses = await this.excludeBounceAddress(data.ccAddresses || []);
data.bccAddresses = await this.excludeBounceAddress(data.bccAddresses || []);
```

## Conclusion

The migration from MySQL 5.7 to 8.0 requires careful attention to SQL queries and configurations in the code. By implementing the suggested updates, you can ensure that the application continues to function correctly with the new database version. Make sure to test all changes thoroughly in a staging environment before deploying to production.