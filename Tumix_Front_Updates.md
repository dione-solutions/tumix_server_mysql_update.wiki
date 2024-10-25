# Introduction
Due mainly to the route `difv2`, we may find cases where some queries fail because of values being set on the query on the frontend side of the application.
Because of that, we have the updates listed below made on the frontend of the web app.

# Topics
- [Invalid Date](#invalid-date)


## 'Invalid Date'
At first, in MySQL version 5, the "Internal Error" does not occur. However, in MySQL version 8, the "Internal Error" occurs, and the following error is received in the tumix_server:

[[/images/front_image_1.png]]

The error occurs because, when executing the query, one of the parameters that should be in DATE format is being passed as the string "Invalid date."

So far, what we have:

The migration from MySQL 5 to MySQL 8 may have caused the error related to the date due to changes in validations and operational modes between the two versions. In MySQL 5, there was more flexibility in handling invalid dates, allowing strings like 'Invalid Date' to be processed without causing errors. However, MySQL 8 introduced stricter validations for data types, especially concerning dates, through the STRICT_TRANS_TABLES mode and other settings. This means that now, invalid dates or malformed strings like 'Invalid Date' result in errors because MySQL 8 requires that dates follow a valid format and does not allow invalid values in DATE or DATETIME columns.

The origin of this error, now identified due to the MySQL 8 update, comes from the way the start and end dates are being passed in the query:

[[/images/front_image_2.png]]

Considering that each time the calendar month is changed, the startDay and lastDay are passed as follows:

[[/images/front_image_3.png]]

This results in the issue occurring in the backend.

In this sense, by checking how these dates are being generated in the file `jp-date-adapter.ts`:

[[/images/front_image_4.png]]

Upon analyzing the code, it was found that there is an issue in defining the variable `ev`, which is coming as "Invalid Date" (returned by `new Date`). To resolve the "Internal Error", a valid date must be passed. This function needs to be reviewed to correctly format the dates and return dates that are indeed valid.

To resolve the issue, a PR was opened that correctly formats the date, and along with that, uses a `setTimeout` to wait for the DOM update during the month change, so that the obtained date is consistent with the current month.

[[/images/front_image_5.png]]