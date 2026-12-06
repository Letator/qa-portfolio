# Final Assessment — Postman and API Testing

## Knowledge quiz

**Result: 10/10 correct answers.**

The user completed the final 10-question knowledge assessment. All answers were correct.

| Topic | Verified knowledge |
|---|---|
| HTTP authentication and authorization | Difference between 401 and 403 |
| HTTP methods | PATCH is commonly used for partial resource updates |
| Postman scripts | Scripts can assert response status and JSON values and save collection variables |
| URL structure | Recognizing a path parameter |
| Response validation | HTTP 200 does not automatically mean the response data is correct |
| Request headers | Content-Type identifies the request body media type, e.g. application/json |
| Variables | Saving a response ID into a collection variable |
| Variable scope | Collection variables and environment variables are distinct scopes |
| Collection Runner | Running collection requests and reviewing test results |
| Demo APIs | A successful JSONPlaceholder write response does not prove persistent storage |

## Follow-up scenario review

The user then reasoned through three practical QA scenarios:

- **PUT:** expected 200 for an existing resource in the discussed example; verify response fields against the submitted representation and, when persistence is required, follow up with GET. The user also identified that a success status alone cannot guarantee correct persistence.
- **PATCH:** expected 200 in the discussed example; verify the changed field and resource ID, and ensure other fields remain unchanged. The user suggested a pre-update GET to save the original JSON and compare it after PATCH.
- **DELETE:** recognized that 200 is possible, checked the response/resource result, and proposed a follow-up GET to verify removal. The review clarified that 204 is also common and that a hard-deleted resource commonly returns 404 on the subsequent GET.

These were oral scenario checks and reasoning exercises. The requests were **not executed and saved as Postman evidence**.

## Overall result

The user demonstrated sufficient conceptual understanding of the covered Postman and API Testing fundamentals to complete this learning stage. The practical portfolio contains executed GET/POST examples and validation scenarios; PUT/PATCH/DELETE are documented as reviewed test designs, not as executed portfolio coverage.
