# Postman Fundamentals — Learning Record

This document records Postman and HTTP/API topics completed during the QA learning program. It complements the executable collection and test-case documents; it is not a substitute for runnable request examples.

## HTTP and REST

Completed topics:
- Client/server request and response model.
- REST API basics and resource-oriented endpoints.
- HTTP methods: GET, POST, PUT, PATCH and DELETE — concepts and request semantics discussed.
- Request URL, path parameters, query parameters, headers and body.
- JSON as a request and response data format.
- Difference between successful HTTP transport and correctness of returned business data.

### Status codes covered

| Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Unauthorized — missing or invalid authentication |
| 403 | Forbidden — authenticated or identified caller lacks permission |
| 404 | Not Found |
| 422 | Unprocessable Content / validation error |
| 500 | Internal Server Error |

Status codes must be interpreted in the context of the API contract. A response status alone does not prove that the response body or business behavior is correct.

## Postman request configuration

Completed topics:
- Creating requests and organizing them into a collection.
- Selecting HTTP methods and configuring request URLs.
- Using path and query parameters.
- Setting request headers, including content-type concepts.
- Sending JSON in a raw request body.
- Authentication concepts: Bearer Token and API Key.
- Understanding collection variables and environments, and when each can be used.
- Referencing variables in request URLs and request data.

## Variables and request chaining

Practical work completed:
- Created and used collection variables such as `baseUrl`, `testUserId` and `userId`.
- Used a value saved from one response in a subsequent request.
- Saved a user ID from a GET response and reused it in a GET-by-ID request.
- Saved the ID returned by a POST response to a collection variable.

Example pattern:

```javascript
const responseData = pm.response.json();
pm.collectionVariables.set("userId", responseData.id);
```

The variable is useful for chaining requests. For APIs that simulate writes, the returned ID does not necessarily mean the resource was persisted on the server.

## Scripts and assertions

Completed topics:
- Postman scripting with JavaScript.
- Post-response scripts and the `pm.test()` test wrapper.
- Assertions with `pm.expect()`.
- Reading JSON response bodies with `pm.response.json()`.
- Checking status codes, data types, array contents, required values and simple formats.
- Storing and retrieving collection variables from scripts.

Example:

```javascript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

const data = pm.response.json();

pm.test("Response is an array", function () {
    pm.expect(data).to.be.an("array");
});
```

## Collection execution

Completed topics:
- Running a collection with the Collection Runner.
- Reviewing request-level test results.
- Interpreting passed and failed assertions.
- A JSONPlaceholder collection run was completed with 8/8 checks passing, as recorded in the learning progress.

A separate Runner report/export for that run is not currently included in the repository evidence folder.

## Practical portfolio artifacts

The following topics have executable or documented artifacts in this repository:
- GET users list and response validation.
- GET user by ID and variable-based request chaining.
- POST user creation and saving the returned ID.
- Negative input validation against QA Bash Sample API.
- Test-case documentation and screenshots for selected executions.

## Topics not yet demonstrated as complete portfolio exercises

The following distinctions are intentional:
- PUT, PATCH and DELETE semantics have been studied, but a sufficiently verified practical set of requests and evidence has not yet been completed.
- Authentication (Bearer Token and API Key), headers, query parameters and environments have been studied, but are not yet represented by a complete standalone set of executable portfolio examples.
- No claim is made that all HTTP methods or authentication flows have been tested against a production API.

