# API Test Cases: Get User by ID

## Scope

Endpoint: `GET https://jsonplaceholder.typicode.com/users/{id}`

For this exercise, the expected valid user ID range is **1–10 inclusive**.

## TC-API-001: Request a user with an ID above the upper boundary

| Field | Description |
|---|---|
| **Objective** | Verify that the API does not return a user outside the allowed ID range. |
| **Preconditions** | The exercise specification states that valid user IDs range from 1 to 10 inclusive. |
| **Request** | `GET /users/11` |
| **Expected status** | `404 Not Found` |
| **Expected response** | The API indicates that the user was not found; it must not return a user object with ID 11. |

### Steps

1. Send a GET request to `https://jsonplaceholder.typicode.com/users/11`.
2. Inspect the HTTP status code and response body.

### Pass criteria

The test passes if the response status is `404 Not Found` and no user object for ID 11 is returned.

### Defect criteria

The test fails if the API returns `200 OK` with a user object whose `id` is `11`, because that contradicts the stated exercise specification.

## Notes

- A test is **Passed** when the actual result matches the expected result. An expected HTTP error such as `404` can therefore be a passing test.
- The range 1–10 is an assumption supplied for this exercise. In a real project, valid ID constraints should be confirmed in the API contract or requirements.
- This is a test-case draft. Execution evidence and actual results have not yet been added.
