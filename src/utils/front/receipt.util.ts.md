# SQL Update Report for Receipt Utility

## Overview

The code provided interacts with a SQL database and contains multiple queries that may fail due to the upgrade from MySQL version 5.7 to 8.0. MySQL 8.0 introduced various changes, including stricter SQL modes, deprecated features, and improved performance optimizations. This report outlines potential issues with the SQL queries and provides suggestions for updates.

## 1. `findById` Method

### Problem
The method `findById` is used in the following line:
```ts
s_c = await ShippingContract.findById(t_n_s[0].shipping_contract_no);
```
In MySQL 8.0, the use of `findById` may not work as expected if the primary key is not explicitly defined or if it is not supported in the ORM being used.

### Solution
Replace `findById` with `findByPk`, which is the standard method in many ORMs (like Sequelize) to find records by primary key.

### Mocked Example
```ts
// Old Code
s_c = await ShippingContract.findById(t_n_s[0].shipping_contract_no);

// Updated Code
s_c = await ShippingContract.findByPk(t_n_s[0].shipping_contract_no);
```

## 2. `findAll` with `include` Options

### Problem
The `include` option used in the `findAll` method may lead to issues if the associated models are not properly defined or if there are changes in the foreign key relationships in MySQL 8.0. For example:
```ts
const chips = await Chip.findAll({
  where: {
    shipping_contract_no: s_c_no,
  },
  include: [
    {
      model: Chip, as: "chipPair",
      required: true
    }
  ]
});
```

### Solution
Ensure that the associations between the models are correctly defined and that the foreign keys are appropriately indexed. If necessary, adjust the `as` property to match the defined alias in the model associations.

### Mocked Example
```ts
// Old Code
const chips = await Chip.findAll({
  where: {
    shipping_contract_no: s_c_no,
  },
  include: [
    {
      model: Chip, as: "chipPair",
      required: true
    }
  ]
});

// Updated Code (if associations are correct)
const chips = await Chip.findAll({
  where: {
    shipping_contract_no: s_c_no,
  },
  include: [
    {
      model: Chip, as: "chipPair", // Ensure this alias is defined in model
      required: true
    }
  ]
});
```

## 3. `findAll` with Nested `include`

### Problem
In the following query:
```ts
const c_rs = await ContractRequest.findAll({
  where: {
    r_shipping_contract_no: s_c_no
  },
  include: [
    {
      model: ContractRequest, as: "contractRequest",
    }
  ]
});
```
If the association is not properly defined, this could lead to errors, especially with the stricter SQL modes in MySQL 8.0.

### Solution
Check the association definitions of the `ContractRequest` model to ensure that the `contractRequest` alias is correctly set up. If necessary, modify the query to adjust or remove the `include`.

### Mocked Example
```ts
// Old Code
const c_rs = await ContractRequest.findAll({
  where: {
    r_shipping_contract_no: s_c_no
  },
  include: [
    {
      model: ContractRequest, as: "contractRequest",
    }
  ]
});

// Updated Code (after validating associations)
const c_rs = await ContractRequest.findAll({
  where: {
    r_shipping_contract_no: s_c_no
  },
  include: [
    {
      model: ContractRequest, as: "contractRequest", // Ensure this alias is defined in model
    }
  ]
});
```

## 4. Handling of `null` Values

### Problem
The code uses checks against `null` values, which may lead to unexpected behavior due to stricter null handling in MySQL 8.0. For example:
```ts
if (!c_r.contractRequest) {
  s_c = await ShippingContract.findByPk(c_r.r_shipping_contract_no);
  if (s_c) {
    res_s_cs.push(s_c);
  }
}
```

### Solution
Consider using more explicit checks for null or undefined values, or handle cases where the expected data might be missing more gracefully.

### Mocked Example
```ts
// Old Code
if (!c_r.contractRequest) {
  s_c = await ShippingContract.findByPk(c_r.r_shipping_contract_no);
  if (s_c) {
    res_s_cs.push(s_c);
  }
}

// Updated Code
if (c_r.contractRequest === null) { // More explicit check
  s_c = await ShippingContract.findByPk(c_r.r_shipping_contract_no);
  if (s_c) {
    res_s_cs.push(s_c);
  }
}
```

## Conclusion

The transition from MySQL 5.7 to 8.0 requires careful consideration of SQL query execution and ORM method calls. By addressing the issues outlined in this report, we can ensure that the code functions correctly in the new database environment. It is essential to test each change thoroughly to verify that the queries return the expected results.