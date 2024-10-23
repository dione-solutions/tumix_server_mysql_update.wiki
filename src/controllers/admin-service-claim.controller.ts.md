# Report on SQL Query Failures After Database Upgrade to MySQL 8.0

## Overview

The transition from MySQL 5.7 to 8.0 introduced several changes that may affect SQL queries executed by the application. Below is a detailed report on specific queries that may fail and suggested updates to ensure compatibility with the new database version.

---

## 1. **Use of `raw` in Queries**

### Problem Description
In MySQL 8.0, the use of `raw: true` has been deprecated in certain contexts. This may lead to unexpected results or errors when executing queries that rely on raw output.

### Example
**Current Code Snippet:**
```ts
const offices = await Office.findAll({
    attributes: ["office_no"],
    where: {
        stop_date: {
            [Op.or]: {
                [Op.gt]: moment().endOf("M").toDate(),
                [Op.eq]: null
            }
        },
        office_no: {
            [Op.notIn]: service_detail_offices
        },
        chargeable: Number(CHARGEABLE.ON)
    },
    raw: true,
    transaction: transaction
});
```

### Suggested Update
Remove the `raw: true` option and handle the data as objects instead.

**Updated Code Snippet:**
```ts
const offices = await Office.findAll({
    attributes: ["office_no"],
    where: {
        stop_date: {
            [Op.or]: {
                [Op.gt]: moment().endOf("M").toDate(),
                [Op.eq]: null
            }
        },
        office_no: {
            [Op.notIn]: service_detail_offices
        },
        chargeable: Number(CHARGEABLE.ON)
    },
    transaction: transaction
});
```

---

## 2. **Implicit Default Values for Columns**

### Problem Description
MySQL 8.0 enforces stricter rules regarding implicit defaults. If a column does not have a default value defined and is not nullable, an error will be thrown when trying to insert or update records.

### Example
**Current Code Snippet:**
```ts
const history = new ServiceClaimIssueHistory();
history.office_no = office_no;
history.demand_month = demand_month;
history.created_user_no = session.manager_no;
history.updated_user_no = session.manager_no;
await history.save({ transaction: tran });
```

### Suggested Update
Ensure all fields have appropriate default values or are explicitly provided upon creation.

**Updated Code Snippet:**
```ts
const history = new ServiceClaimIssueHistory({
    office_no: office_no,
    demand_month: demand_month,
    created_user_no: session.manager_no,
    updated_user_no: session.manager_no
});
await history.save({ transaction: tran });
```

---

## 3. **Transaction Rollback Mechanism**

### Problem Description
When using transactions, the rollback mechanism has slightly changed in MySQL 8.0. If an error occurs, the transaction should be rolled back explicitly.

### Example
**Current Code Snippet:**
```ts
catch (e) {
    console.trace("ApplicationErrorStackTrace");
    console.dir(e);
    tran.rollback();
    throw new Error(e.message);
}
```

### Suggested Update
Use `await` to ensure the rollback is completed before handling the error.

**Updated Code Snippet:**
```ts
catch (e) {
    console.trace("ApplicationErrorStackTrace");
    console.dir(e);
    await tran.rollback();
    throw new Error(e.message);
}
```

---

## 4. **String Comparison Changes**

### Problem Description
MySQL 8.0 has introduced changes in string comparison, particularly with character sets and collations. Queries that rely on string comparisons may not work as expected.

### Example
**Current Code Snippet:**
```ts
await User.update({
    free_limit_date: userInfo.free_limit_date
},  {
    where: {
        user_no: userInfo.user_no
    },
    transaction: tran
});
```

### Suggested Update
Explicitly define the character set and collation for string comparisons to avoid issues.

**Updated Code Snippet:**
```ts
await User.update({
    free_limit_date: userInfo.free_limit_date
},  {
    where: {
        user_no: {
            [Op.eq]: userInfo.user_no,
            collate: 'utf8mb4_general_ci' // Example collation
        }
    },
    transaction: tran
});
```

---

## Conclusion

The transition to MySQL 8.0 requires careful review of SQL queries and database interactions in the application. The identified issues, along with their respective solutions, should help in updating the code to ensure compatibility with the new database version. It is recommended to thoroughly test the application after making these changes to validate that all functionalities work as expected.