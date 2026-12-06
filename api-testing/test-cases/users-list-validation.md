# API Testing: Users List Validation

## Overview

**Project:** API Testing Practice  
**API:** JSONPlaceholder  
**Endpoint:** `GET https://jsonplaceholder.typicode.com/users`  
**Tool:** Postman  
**Testing type:** API functional testing

**Objective:** Verify the HTTP response, response structure, and basic data validation rules for the users list.

**Scope:** The data validation criteria are defined for this learning exercise.

## Test Scenarios

| ID | Test scenario | Expected result |
|---|---|---|
| TC-API-009 | Verify HTTP status code | Status code is `200` |
| TC-API-010 | Verify response data type | Response body is an array |
| TC-API-011 | Verify first user ID is saved | First user's ID is saved to the `testUserId` collection variable |
| TC-API-012 | Verify user IDs are unique and numeric | All IDs are integers and unique |
| TC-API-013 | Verify user names are not empty | Every user has a non-empty name |
| TC-API-014 | Verify basic email format | Every email matches the basic email format |

## Preconditions

- Postman is installed.
- The `QA Learning` collection is available.
- The `baseUrl` collection variable is set to `https://jsonplaceholder.typicode.com`.

## Test Implementation

The following JavaScript assertions are used in the Postman **Post-response** script:

```javascript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

const users = pm.response.json();

pm.test("Response is an array", function () {
    pm.expect(users).to.be.an("array");
});

pm.test("First user ID is saved", function () {
    pm.expect(users).to.be.an("array");
    pm.expect(users.length).to.be.above(0);

    pm.collectionVariables.set("testUserId", users[0].id);

    pm.expect(pm.collectionVariables.get("testUserId"))
        .to.eql(users[0].id);
});

pm.test("All user IDs are unique and numeric", function () {
    pm.expect(users).to.be.an("array");

    const ids = users.map(user => user.id);

    pm.expect(ids.every(id => Number.isInteger(id))).to.be.true;
    pm.expect(new Set(ids).size).to.eql(users.length);
});

pm.test("All user names are not empty", function () {
    pm.expect(users).to.be.an("array");

    const allNamesValid = users.every(user =>
        typeof user.name === "string" &&
        user.name.trim() !== ""
    );

    pm.expect(allNamesValid).to.be.true;
});

pm.test("All emails match the basic email format", function () {
    pm.expect(users).to.be.an("array");

    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

    const allEmailsValid = users.every(user =>
        typeof user.email === "string" &&
        emailRegex.test(user.email)
    );

    pm.expect(allEmailsValid).to.be.true;
});
```

## Test Execution Results

**Latest execution:** 6 tests passed.

## Evidence and Collection

- [Postman test results](../evidence/users-list-validation/users-list-validation-results.png)
- [Postman test script](../evidence/users-list-validation/users-list-validation-script.png)
- [Postman collection (Collection v2.1)](../postman/QA-Learning.postman_collection.json)

## Notes

- The email regular expression checks basic email structure. It does not verify whether an email address actually exists or can receive messages.
- Saving the first user's ID is a Postman workflow check used for request chaining, rather than a validation of the API's business data.
