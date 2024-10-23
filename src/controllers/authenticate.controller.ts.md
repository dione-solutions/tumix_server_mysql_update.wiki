# SQL Query Update Report for Database Migration from MySQL 5.7 to 8.0

## Overview
The migration from MySQL version 5.7 to 8.0 introduces several changes that can impact existing SQL queries. This report identifies the problematic queries in the provided TypeScript code and suggests modifications to ensure compatibility with MySQL 8.0.

---

### 1. **Use of Deprecated SQL Syntax**

**Problem:**
In MySQL 8.0, certain SQL syntax that was permissible in 5.7 is deprecated. Specifically, the use of `Op.eq` and `Op.is` in conjunction with `null` values can lead to unexpected results.

**Affected Query:**
```ts
where: {
    deletedAt: {
        [Op.eq]: null
    }
}
```

**Suggested Update:**
Replace `Op.eq` with `Op.is` for null checks to ensure clarity and maintain compatibility with SQL standards.

**Updated Query:**
```ts
where: {
    deletedAt: {
        [Op.is]: null
    }
}
```

Another example of affected query:
```
const u1res = await User.findOne({
            where: {[Op.and]: [{mail_address: {[Op.eq]: uid}}, {first_certification_datetime: {[Op.not]: null}}]},
            include: ins
        })
```

**Mocked Example:**
```sql
SELECT * FROM user_authorities WHERE deletedAt IS NULL;
```

---

### 2. **Changes in String Comparison in WHERE Clauses**

**Problem:**
MySQL 8.0 has stricter rules regarding string comparisons, especially with `binary` and `non-binary` values.

**Affected Query:**
```ts
where: {
    mail_address: {
        [Op.eq]: uid
    }
}
```

**Suggested Update:**
Ensure that string comparisons are explicitly defined to avoid potential issues with character sets.

**Updated Query:**
```ts
where: {
    mail_address: {
        [Op.eq]: uid,
        [Op.collate]: 'utf8mb4_unicode_ci' // or appropriate collation
    }
}
```

**Mocked Example:**
```sql
SELECT * FROM users WHERE mail_address = 'example@example.com' COLLATE utf8mb4_unicode_ci;
```

---

### 3. **Use of `NOW()` Function**

**Problem:**
The `NOW()` function is still available in MySQL 8.0 but can sometimes lead to unexpected behavior if the timezone settings are not correctly configured.

**Affected Query:**
```ts
where: {
    stop_date: {
        [Op.or]: [
            {
                [Op.gt]: sequelize.fn('NOW')
            },
            {
                [Op.eq]: null
            }
        ]
    }
}
```

**Suggested Update:**
Consider using `CURRENT_TIMESTAMP` for clarity and consistency.

**Updated Query:**
```ts
where: {
    stop_date: {
        [Op.or]: [
            {
                [Op.gt]: sequelize.fn('CURRENT_TIMESTAMP')
            },
            {
                [Op.eq]: null
            }
        ]
    }
}
```

**Mocked Example:**
```sql
SELECT * FROM office WHERE stop_date > CURRENT_TIMESTAMP OR stop_date IS NULL;
```

---

### 4. **Handling of Transactions**

**Problem:**
Implicit transaction handling may behave differently in MySQL 8.0, especially if certain isolation levels are set.

**Affected Code:**
```ts
sequelize.transaction(async (tran: Transaction) => {
    // Transaction Logic
});
```

**Suggested Update:**
Explicitly define the transaction isolation level to ensure consistent behavior across versions.

**Updated Code:**
```ts
sequelize.transaction({ isolationLevel: Transaction.ISOLATION_LEVELS.SERIALIZABLE }, async (tran: Transaction) => {
    // Transaction Logic
});
```

**Mocked Example:**
```sql
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
```

---

### 5. **Use of `sequelize.literal` for Incrementing Values**

**Problem:**
Using `sequelize.literal` for increments may not be optimal in MySQL 8.0 due to potential changes in how literals are interpreted.

**Affected Code:**
```ts
await model.update(
    {
        last_failure_datetime: new Date(),
        failure_combo: sequelize.literal('failure_combo + 1')
    },
    {
        where: conditions,
        transaction: tran
    }
);
```

**Suggested Update:**
Use a parameterized update to ensure that the increment behaves as expected.

**Updated Code:**
```ts
await model.update(
    {
        last_failure_datetime: new Date(),
        failure_combo: sequelize.fn('IFNULL', sequelize.col('failure_combo'), 0) + 1
    },
    {
        where: conditions,
        transaction: tran
    }
);
```

**Mocked Example:**
```sql
UPDATE login_history SET last_failure_datetime = NOW(), failure_combo = IFNULL(failure_combo, 0) + 1 WHERE ...;
```

---

## Conclusion
The migration from MySQL 5.7 to 8.0 necessitates careful attention to SQL syntax and behavior changes. The proposed updates ensure that the queries remain functional and optimal in the new environment. Testing these queries after modification is crucial to verify their correct behavior in the upgraded database.