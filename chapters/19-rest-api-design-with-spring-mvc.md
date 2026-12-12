# Chapter 19: REST API Design with Spring MVC

A REST-style API exposes resources through HTTP. Spring MVC provides controller mappings and message conversion; the application still needs a clear contract. This chapter combines earlier lessons—routes, DTOs, validation, errors, and status codes—into a design clients can use predictably.

## 1. Model resources and operations

Use nouns for resources and HTTP methods for common operations:

```text
GET    /api/books          list books
POST   /api/books          create a book
GET    /api/books/{id}     retrieve one book
PUT    /api/books/{id}     replace a book representation
PATCH  /api/books/{id}     partially change a book
DELETE /api/books/{id}     delete a book
```

Avoid encoding the entire operation in a verb-heavy path such as `/api/createBookNow`. A domain-specific command can justify a subresource or action-oriented endpoint, but begin with resource semantics clients recognize.

Use stable identifiers in URLs. Do not expose private database details merely because they happen to be primary keys; determine whether the identifier is safe and stable for public use.

## 2. Design the request and response shapes

Use request DTOs that contain allowed input and response DTOs that contain public output:

```java
public record CreateBookRequest(String title, String author) {}
public record BookResponse(long id, String title, String author) {}
```

The example omits getters/validation for brevity; a real request type should include constraints and the project-compatible constructor/accessor design. Do not bind directly to a JPA entity. The service maps validated input to the domain/persistence model and maps results to a response DTO.

Be deliberate about `null`, missing fields, and updates. A `PUT` can represent replacement; a `PATCH` can represent selected field changes. Define how omitted properties behave and how clients clear optional values. If the semantics are ambiguous, document them or use an explicit patch command type.

## 3. Use status codes to describe outcomes

Typical choices:

- `200 OK`: request succeeded and a representation is returned.
- `201 Created`: a new resource was created; include a `Location` header when useful.
- `204 No Content`: operation succeeded with no body, often for deletion.
- `400 Bad Request`: malformed or invalid request.
- `401 Unauthorized`: authentication is missing or invalid.
- `403 Forbidden`: authenticated caller lacks permission.
- `404 Not Found`: requested resource does not exist or should not be disclosed.
- `409 Conflict`: request conflicts with current resource state or a uniqueness rule.
- `415 Unsupported Media Type`: request body format is unsupported.
- `500 Internal Server Error`: unexpected failure not caused by a correctable client request.

Exact API policy should be consistent and documented. A status is part of the contract; clients may branch on it even when they ignore the response message.

## 4. A create endpoint

```java
@RestController
@RequestMapping("/api/books")
class BookApiController {
    private final CatalogService catalog;

    BookApiController(CatalogService catalog) {
        this.catalog = catalog;
    }

    @PostMapping
    ResponseEntity<BookResponse> create(@Valid @RequestBody CreateBookRequest request) {
        BookResponse created = catalog.create(request);
        URI location = URI.create("/api/books/" + created.id());
        return ResponseEntity.created(location).body(created);
    }
}
```

This design returns `201 Created`, a `Location` header, and a response body. Use URI-building utilities when application context paths or host information matter; do not assemble absolute links from an untrusted `Host` header without proper validation.

## 5. A delete endpoint

```java
@DeleteMapping("/{id}")
ResponseEntity<Void> delete(@PathVariable long id) {
    catalog.delete(id);
    return ResponseEntity.noContent().build();
}
```

The service should decide whether a missing resource is an error, whether deletion is permitted, and what related data must be preserved. A controller should not issue SQL or implement ownership checks itself.

## 6. Search, filtering, pagination, and sorting

Use query parameters for a collection's search and page controls:

```text
GET /api/books?author=Le%20Guin&page=0&size=20&sort=title,asc
```

Define defaults and maximums. Do not allow an unbounded page size that can exhaust memory or database resources. Validate page numbers and sort keys. A safe sort implementation maps an allowlisted key such as `title` to a known property; do not interpolate an arbitrary user string into SQL or JPQL identifiers.

For large collections, return pagination metadata such as the current page, page size, total or continuation token, and result list. Offset pagination is simple but may become expensive or unstable for frequently changing datasets; cursor pagination can fit some high-volume APIs better. Choose based on workload and document what clients can rely on.

## 7. Idempotency and retries

An operation is idempotent if repeating the same request has the same intended effect as performing it once. GET, PUT, and DELETE are generally expected to be idempotent in HTTP semantics; POST often creates a new effect each time. Networks can fail after the server commits but before the client receives the response, so clients may retry.

For a payment or other critical create operation, use an idempotency key or another deduplication strategy if repeated requests must not create repeated effects. Store the key and outcome with the operation under a suitable transaction. Do not claim an endpoint is safe to retry unless the server behavior supports it.

## 8. Consistent error responses

Use a common error format with stable codes and safe details:

```json
{
  "code": "VALIDATION_FAILED",
  "message": "Check the submitted fields.",
  "fieldErrors": [
    { "field": "title", "message": "Title is required." }
  ]
}
```

The same error shape across endpoints makes clients simpler. Never expose stack traces, SQL, credentials, internal hostnames, or raw exception text. A correlation ID can help support staff locate server logs without exposing the logs to the client.

## 9. Versioning and compatibility

Prefer additive changes when possible: adding an optional response field is often less disruptive than renaming or changing the meaning of an existing field. Removing a field, changing a type, or changing status behavior can break clients. Versioning may use a path, header, or media type; choose one policy and document support and deprecation windows.

Do not version every small internal change. Version when public contract compatibility requires it. Keep API documentation and tests aligned with each supported version.

## 10. Security and CORS boundaries

Every endpoint must make authorization decisions server-side. A hidden UI button or an unguessable URL is not an access control. Apply authentication and authorization using an appropriate security framework and test both permitted and denied cases.

CORS controls which browser origins can read cross-origin responses; it is not authentication and does not block all non-browser clients. Configure allowed origins, methods, and headers narrowly for the actual client applications. Avoid wildcard origins combined with credentials.

## 11. API tests

An MVC integration test should verify method/path matching, JSON conversion, status, headers, and response shape. A service test should verify business rules. A repository integration test should verify SQL or persistence behavior. Use the right test boundary for the claim being made.

Test at least one success and one failure for each important endpoint. Check that invalid input produces a client error, missing resources have consistent semantics, unauthorized requests are denied, and internal error details stay private.

## Exercises with answers

### Exercise 1: resource URLs

Which is clearer for retrieving book 42: `GET /api/getBook/42` or `GET /api/books/42`?

**Answer:** `GET /api/books/42` uses a resource noun and the HTTP method to express the read.

### Exercise 2: create response

An endpoint successfully creates a book. What status and optional header are commonly useful?

**Answer:** `201 Created` and a `Location` header identifying the newly created resource.

### Exercise 3: sorting safety

Why should the API map requested sort keys to an allowlist?

**Answer:** Column/property identifiers generally cannot be safely bound as ordinary SQL values. An allowlist prevents arbitrary query fragments and ensures only supported sorts are used.

### Exercise 4: POST retry

Why can blindly retrying a POST after a timeout create a duplicate?

**Answer:** The original request may have committed even though the client did not receive the response. A retry may create a second resource unless the endpoint has idempotency/deduplication behavior.

### Exercise 5: CORS meaning

Does enabling CORS prove that a caller is authenticated?

**Answer:** No. CORS is a browser cross-origin access policy. Authentication identifies a caller and authorization decides what they may do.

## Challenge: design a complete book endpoint contract

Specify list, create, read-by-ID, and delete operations. Include methods, paths, request/response bodies, statuses, one validation error, one missing-resource error, and a security rule.

### Worked solution sketch

- `GET /api/books?page=0&size=20`: returns a page of `BookResponse` objects with `200`.
- `POST /api/books`: accepts `{title, author}`, validates both, returns `201`, a `Location` header, and the created response.
- `GET /api/books/{id}`: returns one response with `200`, or a safe `404` error with `BOOK_NOT_FOUND`.
- `DELETE /api/books/{id}`: requires the caller to own the book or have an authorized librarian role; returns `204` after success.
- Missing title on create returns `400` with `VALIDATION_FAILED` and a field error.

Tests should check each route at the MVC boundary, service-level ownership behavior, and that denied callers cannot delete another user's resource.

## Key takeaways

- Design URLs around resources and use HTTP methods consistently.
- DTOs define the public contract; entities remain persistence details.
- Status codes, headers, and error codes are client-facing behavior.
- Bound pagination and allowlist sort fields.
- Design idempotency before advising clients to retry writes.
- CORS does not replace authentication or authorization.

## Further reading

- [Spring MVC REST controllers](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-methods/responsebody.html)
- [HTTP semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [Problem details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457)
