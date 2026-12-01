# Task 4: Web Forms & Native Validation

## 1. Registration Form

The registration form collects student information, account details, course preferences and additional information.

HTML native validation attributes are used, including:
- required
- minlength
- maxlength
- min
- max
- pattern
- type="email"

No JavaScript is used for validation.

## 2. Validation Test Results

| Field | Input used | Expected result | Actual result |
|---|---|---|---|
| Full name | Empty | Required field message | Fill after testing |
| Email | firdousgmail.com | Invalid email message | Fill after testing |
| Full name | Al | Minimum length message | Fill after testing |
| Username | abc@ | Pattern validation message | Fill after testing |
| Age | 120 | Number range message | Fill after testing |
| Start date | 2026-11-30 | Date range message | Fill after testing |
| Password | 123 | Minimum length message | Fill after testing |
| Agreement | Unchecked | Required checkbox message | Fill after testing |

## 3. GET and POST Methods

GET sends form data through the URL as a query string. For example:

register.html?q=HTML

POST sends form data in the request body instead of placing the submitted values in the URL.

The registration form uses POST, while the search form uses GET.

## 4. Button Types

- Submit: Sends the form data for processing.
- Reset: Restores the form controls to their initial values.
- Button: A general button that does not submit or reset a form by default.

## 5. Why Browser Validation Is Not Enough

Browser validation improves user experience by checking data before submission. However, users can bypass browser validation or send requests directly to a server.

A real server must validate and verify all submitted data again to protect the application and its information.