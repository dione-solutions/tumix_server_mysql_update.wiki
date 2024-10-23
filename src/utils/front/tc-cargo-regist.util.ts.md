# Report on SQL Query Failures after Database Upgrade from MySQL 5.7 to 8.0

## Overview
The transition from MySQL 5.7 to 8.0 introduces several changes that can affect existing SQL queries. This report identifies the segments of TypeScript code that are likely failing due to these changes, describes the problems, and provides examples of how to update the queries to ensure compatibility with the new database version.

### Identified Issues

1. **Use of `CALL` Statement in `deleteCargo` Method**
   - **Problem**: The use of the `CALL` statement for stored procedures may require explicit permissions or changes in the way security is handled in MySQL 8.0.
   - **Current Code**:
     ```ts
     await sequelize.query(
         'CALL deleteCargo(:cargoNo, :userNo, :batchFileNo);',
         { replacements: { cargoNo, batchFileNo, userNo}, transaction: t, },
     )
     ```
   - **Solution**: Ensure that the user has the necessary permissions to execute stored procedures. If there are issues with the stored procedure itself, verify that it is compatible with MySQL 8.0.

   **Mocked Example**:
   ```sql
   CALL deleteCargo(1, 100, NULL);
   ```

2. **Changes in Default SQL Modes**
   - **Problem**: MySQL 8.0 has a different set of default SQL modes which could lead to stricter checks on NULL values, duplicate entries, etc.
   - **Current Code**:
     ```ts
     const cargos = await Cargo.findAll({
         attributes: ['cargo_no'],
         where: {
             cargo_no: cargo_no,
             created_office_no: session.office_no
         },
         transaction: t,
     });
     ```
   - **Solution**: Review the SQL modes and adjust queries accordingly. If stricter checks are causing issues, consider specifying `NO_ZERO_DATE`, `NO_ZERO_IN_DATE`, or other applicable modes.

   **Mocked Example**:
   ```sql
   SELECT cargo_no FROM Cargo WHERE cargo_no IS NOT NULL AND created_office_no = 1;
   ```

3. **Increased Use of JSON and Data Types**
   - **Problem**: MySQL 8.0 introduces new data types and better support for JSON, which may affect how data is handled and queried.
   - **Current Code**:
     ```ts
     const shippingContracts = await ShippingContract.findAll({
         attributes: ['shipping_contract_no'],
         where: {
             sales_cargo_no: cargo_no
         },
         include: [
             {model: ContractRequest, as: 'rContractRequest'},
             {model: ContractRequest, as: 'cContractRequest'}
         ]
     });
     ```
   - **Solution**: Ensure that the models and attributes being queried are compatible with the new data types. If there are changes in the structure of the underlying tables (e.g., JSON columns), make the necessary adjustments.

   **Mocked Example**:
   ```sql
   SELECT shipping_contract_no FROM ShippingContract WHERE sales_cargo_no = 1;
   ```

4. **Paranoid Mode Handling**
   - **Problem**: The use of `paranoid: false` may behave differently in MySQL 8.0.
   - **Current Code**:
     ```ts
     const shippingContracts = await ShippingContract.findAll({
         attributes: ['shipping_contract_no', 'agreement_no', 'sales_cargo_no', 'created_cargo_no'],
         where: {
             sales_cargo_no: cargo_no
         },
         paranoid: false,
         transaction: t
     });
     ```
   - **Solution**: Verify the configuration of the Sequelize model and ensure that the use of paranoid mode is consistent with the expected behavior in MySQL 8.0.

   **Mocked Example**:
   ```sql
   SELECT * FROM ShippingContract WHERE sales_cargo_no = 1 AND deleted_at IS NULL;
   ```

## Conclusion
The upgrade from MySQL 5.7 to 8.0 can introduce several compatibility issues that affect existing SQL queries in the TypeScript code. It is essential to review the queries for compliance with the new SQL modes, permissions for stored procedures, and any changes in data types. By addressing these issues, the code can be updated to function correctly with the new database version.