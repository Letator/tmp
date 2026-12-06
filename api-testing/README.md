# API Testing — Postman

Учебный проект по тестированию REST API в Postman. Здесь собраны коллекция запросов, тест-кейсы, результаты выполнения и краткий перечень освоенных навыков.

## Project contents

| Path | Description |
|---|---|
| [postman/QA-Learning.postman_collection.json](postman/QA-Learning.postman_collection.json) | Экспорт Postman Collection v2.1 |
| [test-cases/users-list-validation.md](test-cases/users-list-validation.md) | Проверки списка пользователей JSONPlaceholder |
| [test-cases/users-get-by-id.md](test-cases/users-get-by-id.md) | Проверки получения пользователя по ID, включая граничные значения |
| [test-cases/create-user-validation.md](test-cases/create-user-validation.md) | Негативные проверки и валидация входных данных QA Bash Sample API |
| [evidence/](evidence/) | Скриншоты выполнения запросов и проверок |

## Skills covered

### HTTP and REST fundamentals
- REST API request/response structure.
- HTTP methods: GET, POST and PUT — studied during the learning block.
- HTTP status codes: 200, 201, 204, 400, 401, 403, 404, 422 and 500.
- JSON request bodies and response parsing.
- Path parameters, query parameters and request headers.
- Authentication concepts: Bearer Token and API Key.

### Postman
- Creating and organizing collections and requests.
- Collection variables and environments.
- Using variables in request URLs and request data.
- Passing data between requests (request chaining).
- Pre-request and Post-response scripts.
- Writing JavaScript assertions with `pm.test()` and `pm.expect()`.
- Positive and negative API testing.
- Running collections and reviewing test results.

## What is demonstrated by the current collection

The exported collection currently contains:
- GET `/users` on JSONPlaceholder, including response structure and data checks.
- GET `/users/{id}`, using the `testUserId` collection variable.
- POST user creation on QA Bash Sample API, saving the returned ID to `userId`.
- A nested POST validation group with negative and invalid-input scenarios.

The collection uses the `baseUrl`, `testUserId` and `userId` collection variables. The GET requests use JSONPlaceholder; the POST creation and validation requests use the separate QA Bash Sample API.

## Practice results

- The users-list validation document records **6 passing checks**.
- The learning record for the JSONPlaceholder collection run records **8/8 checks passed**. The corresponding run report/export is not currently stored as a separate evidence file in this repository.
- The QA Bash input-validation scenarios are documented with observed responses. The document correctly distinguishes observed behavior from confirmed defects because no formal API contract was available.

## Scope and limitations

- Bearer Token, API Key, headers, query parameters and environments are included in the completed learning scope, but are not all represented as standalone requests or environment exports in the current collection.
- PUT, PATCH and DELETE have not yet been completed as a sufficiently verified Postman portfolio exercise. They are intentionally not presented as completed practical coverage.
- JSONPlaceholder is a demo API. Simulated write responses should not be treated as proof that server-side data was persistently changed.
- The ID range 1–10 in the GET-by-ID test cases is an exercise requirement, not a claim about a formal JSONPlaceholder API contract.

## Next steps

1. Complete and verify meaningful PUT, PATCH and DELETE exercises.
2. Add request and response evidence for those operations.
3. Add an exported environment or clearly documented variable setup if needed.
4. Re-run the final collection and save a consistent execution report.

---

This is a learning portfolio. It documents the work completed so far and explicitly separates demonstrated artifacts from topics that have been studied but are not yet fully represented in the collection.
