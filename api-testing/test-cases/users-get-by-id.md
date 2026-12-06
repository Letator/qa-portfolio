# API Test Cases: Get User by ID

## 1. Test suite information

| Field | Value |
|---|---|
| Test suite | Get User by ID |
| API | JSONPlaceholder |
| Endpoint | `GET /users/{id}` |
| Base URL | `https://jsonplaceholder.typicode.com` |
| Scope | Verify API behavior for user IDs at and immediately above the upper boundary of the allowed range |
| Specification for this exercise | Valid user IDs are integers from **1 to 10 inclusive** |

> **Important:** The range 1–10 is an exercise requirement, not a claim about a formally published JSONPlaceholder contract. In a real project, the allowed range and error behavior must be confirmed against the API documentation or agreed requirements.

## 2. Test cases

### TC-API-001 — Reject an ID above the upper boundary

| Field | Value |
|---|---|
| **Test case ID** | TC-API-001 |
| **Title** | Verify that a request with an ID above the upper boundary is rejected |
| **Objective** | Verify that the API does not return a user for an ID outside the allowed range |
| **Test type** | Negative; boundary value |
| **Test technique** | Boundary Value Analysis (BVA) |
| **Preconditions** | 1. The API is available. 2. The exercise specification defines the valid ID range as 1–10 inclusive. |
| **Test data** | `id = 11` |
| **HTTP method** | GET |
| **Request** | `GET https://jsonplaceholder.typicode.com/users/11` |

#### Test steps

| Step | Action | Expected result |
|---|---|---|
| 1 | Send a GET request to `/users/11`. | The request is processed by the API. |
| 2 | Check the HTTP response status code. | The status code is `404 Not Found`. |
| 3 | Inspect the response body. | The response indicates that the user was not found; it does not contain a user object with `id = 11`. |

#### Pass / fail criteria

- **Pass:** The API returns `404 Not Found` and does not return a user object with `id = 11`.
- **Fail:** The API returns a successful response containing a user object with `id = 11`, or otherwise violates the expected not-found behavior defined for this exercise.

---

### TC-API-002 — Accept the upper boundary ID

| Field | Value |
|---|---|
| **Test case ID** | TC-API-002 |
| **Title** | Verify that a request with an ID equal to the upper boundary returns the user |
| **Objective** | Verify that the upper boundary of the allowed ID range is inclusive |
| **Test type** | Positive; boundary value |
| **Test technique** | Boundary Value Analysis (BVA) |
| **Preconditions** | 1. The API is available. 2. The exercise specification defines the valid ID range as 1–10 inclusive. 3. A user with `id = 10` exists. |
| **Test data** | `id = 10` |
| **HTTP method** | GET |
| **Request** | `GET https://jsonplaceholder.typicode.com/users/10` |

#### Test steps

| Step | Action | Expected result |
|---|---|---|
| 1 | Send a GET request to `/users/10`. | The request is processed by the API. |
| 2 | Check the HTTP response status code. | The status code is `200 OK`. |
| 3 | Inspect the response body. | The response contains a user object, and its `id` field is the number `10`. |

#### Pass / fail criteria

- **Pass:** The API returns `200 OK` and the response body contains the requested user with numeric `id = 10`.
- **Fail:** The API returns an error status, does not return a user object, or returns a user whose `id` is missing, has the wrong type, or is not equal to `10`.

## 3. Execution results

| Test case | Input | Actual result | Status |
|---|---|---|---|
| TC-API-000 — Variable-based GET by ID | `testUserId = 1` | `200`; returned ID matched the variable; user name `Leanne Graham` was saved/read. All 3 Postman checks passed. | PASS |
| TC-API-002 — Upper boundary | `id = 10` | `200`; user object returned with `id = 10` and name `Clementina DuBuque`. | PASS |
| TC-API-001 — Above upper boundary | `id = 11` | `404`; response body was the empty JSON object `{}`. | PASS |

**Overall: 3 scenarios passed.** Results were supplied as execution observations in the learning session. Separate screenshot evidence has not been added to this repository.

## 4. Test design notes

- The upper boundary is `10`; `10` is a valid boundary value, while `11` is the first value immediately above it.
- A negative test can pass when the API returns the expected error status. The HTTP status itself does not determine whether the test passed; the actual result must be compared with the expected result.
- The expected status codes in these cases are based on the exercise requirements. In a real project, expected status codes and response schemas must come from the API contract or agreed requirements.
