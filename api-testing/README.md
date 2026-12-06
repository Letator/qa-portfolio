# API Testing — Postman

Учебный проект по тестированию REST API в Postman. Здесь собраны коллекция запросов, тест-кейсы, результаты выполнения и краткий перечень освоенных навыков.

## Project contents

| Path | Description |
|---|---|
| [postman/QA-Learning.postman_collection.json](postman/QA-Learning.postman_collection.json) | Экспорт Postman Collection v2.1 |
| [test-cases/users-list-validation.md](test-cases/users-list-validation.md) | Проверки списка пользователей JSONPlaceholder |
| [test-cases/users-get-by-id.md](test-cases/users-get-by-id.md) | Проверки получения пользователя по ID, включая граничные значения |
| [test-cases/create-user-validation.md](test-cases/create-user-validation.md) | Негативные проверки и валидация входных данных QA Bash Sample API |
| [test-cases/http-methods-put-patch-delete.md](test-cases/http-methods-put-patch-delete.md) | Практические QA-сценарии и критерии проверки PUT, PATCH и DELETE |
| [learning-notes/postman-fundamentals.md](learning-notes/postman-fundamentals.md) | Конспект изученных возможностей Postman и HTTP/API |
| [learning-notes/final-assessment.md](learning-notes/final-assessment.md) | Итоговая проверка знаний и разбор практических сценариев |
| [evidence/](evidence/) | Скриншоты выполнения запросов и проверок |

## Skills covered

### HTTP and REST fundamentals
- Client/server request and response model; REST API and resource-oriented endpoints.
- HTTP methods: GET, POST, PUT, PATCH and DELETE — semantics and QA verification approach.
- HTTP status codes: 200, 201, 204, 400, 401, 403, 404, 422 and 500.
- JSON request bodies and response parsing.
- Path parameters, query parameters and request headers.
- Authentication concepts: Bearer Token and API Key.
- Distinguishing a successful HTTP response from correct business behavior and persisted data.

### Postman
- Creating and organizing collections and requests.
- Collection variables and environments.
- Using variables in request URLs and request data.
- Passing data between requests (request chaining).
- Pre-request and Post-response scripts.
- JavaScript assertions with `pm.test()`, `pm.expect()` and `pm.response.json()`.
- Positive and negative API testing.
- Running collections with Collection Runner and reviewing test results.

## What is demonstrated by the current collection

The exported collection currently contains:
- GET `/users` on JSONPlaceholder, including response structure and data checks.
- GET `/users/{id}`, using the `testUserId` collection variable. The variable-based check and boundary cases are documented with actual results.
- POST user creation on QA Bash Sample API, saving the returned ID to `userId`.
- A nested POST validation group with missing-field and invalid-input scenarios.

The collection uses the `baseUrl`, `testUserId` and `userId` collection variables. The GET requests use JSONPlaceholder; the POST creation and validation requests use the separate QA Bash Sample API.

## Practice results

- The users-list validation document records **6 passing checks**.
- An earlier learning run recorded **8/8 checks passed**. A later full Collection Runner execution, documented in [collection-runner-results.md](evidence/collection-runner/collection-runner-results.md), completed **30/30 tests passed**, with 0 failures, 0 skipped tests and 0 errors. The two screenshots are included in the [Collection Runner evidence folder](evidence/collection-runner/).
- GET by ID was executed with `testUserId = 1`: status `200`, returned ID matched the variable, and the user's name was saved/read successfully (**3/3 checks passed**).
- Boundary checks for GET by ID were executed: `id=10` returned `200` with the user object; `id=11` returned `404` with an empty JSON object (`{}`). Both matched the expected results for the exercise. Details: [users-get-by-id.md](test-cases/users-get-by-id.md).
- The QA Bash input-validation scenarios were executed manually in Postman. Observed responses are documented; potential validation gaps are not labelled confirmed defects because no formal API contract was available.
- The final Postman knowledge assessment was completed with **10/10 correct answers**.
- PUT, PATCH and DELETE were reviewed through practical QA scenarios: expected status codes, response-body checks, preservation of unchanged fields, and follow-up GET verification. These scenarios were discussed and designed, but were **not executed and captured as Postman evidence**.

## Scope and limitations

- Bearer Token, API Key, headers, query parameters and environments are included in the completed learning scope, but are not all represented as standalone runnable examples or exported environment files in the current collection.
- PUT, PATCH and DELETE semantics and verification strategies have been studied. The repository does not claim that a complete executable portfolio suite for these methods has been run.
- JSONPlaceholder is a demo API. Simulated write responses should not be treated as proof that server-side data was persistently changed or deleted.
- The ID range 1–10 in the GET-by-ID test cases is an exercise requirement, not a claim about a formal JSONPlaceholder API contract.

## Optional portfolio improvements

1. Run PUT, PATCH and DELETE against a stateful test API with a known contract, then save requests, assertions and execution evidence.
2. Save a separate Collection Runner report/export for the final collection run.
3. Add an exported environment only if it can be shared safely without secrets.

---

This is a learning portfolio. It separates executed tests, documented test designs, and topics verified through knowledge assessment.
