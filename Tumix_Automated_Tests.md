# Automated Tests

## Overview

From the tests conducted against the database so far, we have the following files covered by the tests:

``` 
src/utils/company-info.util.spec.ts 
src/utils/front/address-search.util.ts 
src/utils/front/admin-service-claim.util.ts 
src/utils/front/agency_master.util.ts 
src/utils/front/agreement.util.ts 
src/utils/front/allowance-master.util.ts 
src/utils/front/allowance-relation-master.util.ts 
src/utils/front/allowance-set-master.util.ts 
src/utils/front/alternate-user.util.ts 
src/utils/front/bill-output.util.ts 
src/utils/front/calculate-over-time.util.ts 
src/utils/front/cargo-load-place.util.ts 
src/utils/front/cargo-negotiation.util.ts 
src/utils/front/cargo-pattern-management.util.ts 
src/utils/front/cargo.util.ts 
src/utils/front/challenge-authentication.util.ts 
src/utils/front/chip.util.ts 
src/utils/front/compliance-alert.util.ts 
src/utils/front/compliance-info-type.util.ts 
src/utils/front/contract-request.util.ts 
src/utils/front/custom-attendance-column.util.ts 
src/utils/front/daily-work.util.ts 
src/utils/front/demand-list-search.util.ts 
src/utils/front/desktopnotice-management.util.ts 
src/utils/front/dispatch-cargo-search-baloon.util.ts 
src/utils/front/dispatch-chip.util.ts 
src/utils/front/dispatch-timeline-zan.util.ts 
src/utils/front/dispatch.util.ts 
src/utils/front/distance.util.ts 
src/utils/front/driver.util.ts 
src/utils/front/edit-log.util.ts 
src/utils/front/hr-external-custom-column.util.ts 
src/utils/front/hr-working-data.util.ts 
src/utils/front/inquiry.util.ts 
src/utils/front/notice.util.ts 
src/utils/front/operation-setting.util.ts 
src/utils/front/truck-number-setting-input-history.util.ts 
src/utils/front/user-sort-setting.util.ts 
src/utils/front/variable-work-term-setting.util.ts 
src/utils/front/variable-work.util.ts 
src/utils/front/web-push.util.ts 
src/utils/front/withdrawal.util.ts 
src/controllers/authenticate_controller.ts 
```

Among these files, we identified some issues. In certain scenarios, the problem arose due to a simple mismatch between the database state (contained in the dumps we use as a reference) and the operations performed by the code. In other scenarios (only two, listed below), actual problems were found in the production code.

## bill-output.util.spec.ts

In this file, we found an error related to a reference to a non-existent column in the database. Below is an image of the error:

[[/images/tests_1.png]]

In this case, when we searched for the route that executes the method in the image (POST/billOutput/select), we found a reference to it in the application's frontend, but it seems that this route is not being used. In other words, we did not find any system impact, and this could be a case of legacy code left behind.

## cargo-pattern-management.util.spec.ts

In this file, we found an error in the execution of a delete caused by the incorrect use of a map method.

Here, the route executing the code is the delete on the page shown below:

[[/images/tests_2.png]]

In this case, we could not reproduce the error in any of the environments (whether sandbox or development). We are still trying to understand why this happens.

When we tested locally with the database in version 5.7, the error did not occur. Therefore, there are indications that this could also be a problem related to the database version upgrade.

In any case, it is worth highlighting the findings and the solution to the problem, which are shown in the images below containing a "before and after" of the issue. From the images, you can see that there was a problem when passing a parameter to execute a "destroy" in Sequelize. A map was added, but a variable to assign the value of the map was not declared.

**Before:**

[[/images/tests_3.png]]
[[/images/tests_4.png]]

**After:**

[[/images/tests_5.png]]