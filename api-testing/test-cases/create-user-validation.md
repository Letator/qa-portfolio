# API Testing: Create User Validation

## Overview

**Project:** API Testing Practice  
**API:** QA Bash Sample API  
**Endpoint:** `POST https://www.qabash.com/api/tools/sample-api/users`  
**Tool:** Postman  
**Testing type:** API negative and input validation testing

**Objective:** Explore how the API handles missing required fields, invalid data types, out-of-range values, and unexpected fields.

**Scope:** This is an exploratory learning exercise. No formal API schema or validation specification was available. The results below describe observed behavior and must not be treated as confirmed defects without checking the API contract.

## Preconditions

- Postman is installed.
- The `QA Learning` collection is available.
- The `Create user` request uses the endpoint above.
- Requests are sent with a JSON body.

## Test Scenarios and Observed Results

| ID | Scenario | Test data | Observed result |
|---|---|---|---|
| TC-API-015 | Submit an empty JSON object | `{}` | `422`; response says `"name" and "email" are required.` |
| TC-API-016 | Omit the required email field | `{"name":"Test User"}` | `422`; response says `"name" and "email" are required.` |
| TC-API-017 | Submit an invalid email format | `email: "not-an-email"` | `201 Created`; request accepted |
| TC-API-018 | Submit a number as the name | `name: 12345` | `201 Created`; number returned unchanged |
| TC-API-019 | Submit a number as the email | `email: 12345` | `201 Created`; number returned unchanged |
| TC-API-020 | Submit an unexpected field | `unexpected: "extra value"` | `201 Created`; field was not present in the response |
| TC-API-021 | Submit a negative age | `age: -5` | `201 Created`; negative value returned unchanged |
| TC-API-022 | Submit a string as the age | `age: "twenty"` | `201 Created`; string returned unchanged |
| TC-API-023 | Submit a string as the active flag | `active: "yes"` | `201 Created`; string returned unchanged |

## Example Requests

### Invalid field types

```json
{
    "name": 12345,
    "email": 12345,
    "age": "twenty",
    "active": "yes"
}
```

### Unexpected field

```json
{
    "name": "Test User",
    "email": "test@example.com",
    "unexpected": "extra value"
}
```

### Out-of-range value

```json
{
    "name": "Test User",
    "email": "test@example.com",
    "age": -5
}
```

## Summary

- The API rejects requests when required `name` and/or `email` data are missing, returning `422`.
- The API accepted an invalid email format and non-string values for `name` and `email`, returning `201 Created`.
- The API accepted a negative number and a string for `age`.
- The API accepted a string for `active`, although the normal response uses a Boolean value.
- An unexpected field was absent from the response. This does not establish whether the field was ignored, stored, or filtered from the response.

## Potential Validation Gaps

The observed behavior suggests that the endpoint may not validate:

- The string type and format of `name` and `email`.
- The expected type and allowed range of `age`.
- The Boolean type of `active`.

These are potential validation gaps, not confirmed defects. Confirmation requires an API contract defining the expected field types, formats, and constraints.

## Execution Status

All listed scenarios were executed manually in Postman. The observed HTTP statuses and response values are recorded above.

## Collection

[Postman collection (Collection v2.1)](../postman/QA-Learning.postman_collection.json)
