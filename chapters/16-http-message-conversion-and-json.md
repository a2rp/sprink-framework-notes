# Chapter 16: HTTP Message Conversion and JSON

An HTTP request or response body is bytes on the wire. Application code usually wants Java objects instead. Spring MVC uses **HTTP message converters** to read a request body into a Java type and write a return value as a response body. JSON is a common format, but the conversion boundary should remain explicit and safe.

## 1. The role of a message converter

The request header `Content-Type` describes the format of the body the client sent. The `Accept` header describes formats the client can receive. Spring selects a converter that can read or write the relevant media type and Java type.

```text
JSON request bytes
  → JSON message converter
  → Java request DTO

Java response DTO
  → JSON message converter
  → JSON response bytes
```

The exact converters depend on application configuration and libraries on the classpath. A JSON library such as Jackson is commonly used, but verify the setup for the plain Framework project you are building.

## 2. Read JSON with `@RequestBody`

Define a request DTO that contains only caller-controlled fields:

```java
public class CreateBookRequest {
    private String title;
    private String author;

    public String getTitle() { return title; }
    public void setTitle(String title) { this.title = title; }
    public String getAuthor() { return author; }
    public void setAuthor(String author) { this.author = author; }
}
```

Then receive it in a controller:

```java
@PostMapping("/api/books")
ResponseEntity<BookResponse> create(@RequestBody CreateBookRequest request) {
    BookResponse created = catalog.create(request);
    return ResponseEntity.status(HttpStatus.CREATED).body(created);
}
```

`@RequestBody` asks Spring to convert the request body. If the JSON is malformed or cannot be mapped to the type, the request fails before the service is called. Validation can be added at this boundary; see Chapter 10.

## 3. Write JSON with `@RestController`

In a `@RestController`, return values are written to the body by default:

```java
public record BookResponse(long id, String title, String author) {}

@GetMapping("/api/books/{id}")
BookResponse find(@PathVariable long id) {
    return catalog.findBook(id);
}
```

When a converter is configured, Spring serializes the response object to JSON. In a plain `@Controller`, `@ResponseBody` can mark an individual method's return value as body data. Without body semantics, a string may be interpreted as a view name.

For projects that do not support Java records, use an immutable class with the accessors required by the configured JSON converter. Keep response DTOs separate from JPA entities to control which fields leave the application.

## 4. `ResponseEntity` for status and headers

`ResponseEntity<T>` lets a controller describe a response body, status, and headers together:

```java
@PostMapping("/api/books")
ResponseEntity<BookResponse> create(@RequestBody CreateBookRequest request) {
    BookResponse created = catalog.create(request);
    URI location = URI.create("/api/books/" + created.id());
    return ResponseEntity.created(location).body(created);
}
```

This returns a `201 Created` status and a `Location` header. The API should define which status and headers clients can expect. Avoid returning `200 OK` for every outcome if a more meaningful status describes creation, validation failure, missing resources, or no-content deletion.

## 5. Content types and unsupported formats

If a client sends XML but only JSON conversion is configured, the server may reject the request as unsupported media type. If the client asks for a response format the server cannot produce, content negotiation may fail. Help clients by documenting supported formats and setting appropriate `Content-Type` and `Accept` headers.

```text
Content-Type: application/json
Accept: application/json
```

Use `consumes` and `produces` mapping attributes when an endpoint intentionally supports a specific set of formats. Do not claim that an endpoint supports every format unless the converter configuration actually does.

## 6. DTOs define a stable contract

An API response is a public interface. Returning a persistence entity couples JSON structure to database implementation and may expose fields such as internal notes, audit metadata, or password hashes. It may also serialize lazy relationships unexpectedly.

Use distinct types for create input, update input, and output when their fields differ:

```text
CreateBookRequest: title, author
UpdateBookRequest: title, author, optional edition
BookResponse: id, title, author, createdAt
```

Map deliberately between these DTOs and the domain model. For updates, decide whether omitted fields mean “leave unchanged,” “clear,” or “invalid”; JSON `null` and an absent property can have different meanings depending on the design.

## 7. Serialization pitfalls

- **Unexpected field exposure:** avoid returning entities with internal properties.
- **Lazy relationship traversal:** serializing an object graph can trigger extra database queries or fail after a persistence context closes.
- **Infinite recursion:** bidirectional references can serialize parent → child → parent repeatedly. Use a DTO shape designed for the response.
- **Date/time ambiguity:** define formats and time zones in the API contract.
- **Numbers and precision:** avoid binary floating point for exact money values; use an appropriate decimal type and explicit JSON policy.
- **Large responses:** paginate collections and avoid returning unbounded datasets.

## 8. Custom converters

The built-in converter set handles common formats. A custom `HttpMessageConverter` may be useful for a specialized media type, but it is usually unnecessary for normal JSON DTOs. Before implementing one, check whether a configured JSON library, formatter, or existing converter solves the problem. A custom converter must handle supported types, media types, malformed data, and resource limits correctly.

## 9. Error behavior at the conversion boundary

Malformed JSON and type-mapping failures are client request errors. The server should return a stable, safe error response and avoid exposing parser stack traces. Centralized exception handling can translate conversion failures and validation errors into one API error shape; Chapter 18 covers exception handling and Chapter 19 covers API response design.

Do not echo arbitrary request bodies into error messages or logs. They may contain personal data, credentials, or malicious content. Log only what is needed and sanitize untrusted values.

## 10. Testing message conversion

An MVC integration test can send JSON to a controller and inspect the HTTP status, headers, and JSON fields. Test:

- valid JSON maps to the expected service input;
- malformed JSON returns a safe client error;
- unsupported content types are rejected clearly;
- the response includes only documented fields;
- status and `Location` headers match the API contract.

A plain unit test of the controller method does not exercise message conversion. Use the MVC test support when conversion and routing are the behavior under test.

## Exercises with answers

### Exercise 1: request headers

What does `Content-Type: application/json` describe: the incoming body format or the format the client wants back?

**Answer:** It describes the format of the body the client sent. The `Accept` header communicates which response formats the client can accept.

### Exercise 2: understand `@RequestBody`

What does Spring do for a controller parameter annotated with `@RequestBody CreateBookRequest`?

**Answer:** It selects a message converter to read the HTTP body and convert it to `CreateBookRequest`. If conversion fails, the service method is not normally invoked.

### Exercise 3: design status

What status is commonly used when a new book has been created successfully?

**Answer:** `201 Created` is a common response. The API can also return a `Location` header identifying the created resource.

### Exercise 4: entity response risk

Give two reasons not to serialize a JPA entity directly as the API response.

**Answer:** It may expose internal fields and may traverse lazy/bidirectional relationships, causing extra queries, failures, or recursive JSON. A dedicated response DTO creates a controlled contract.

### Exercise 5: malformed body

A client sends invalid JSON syntax. Should the API report an internal `500` stack trace to the client?

**Answer:** No. It should return a safe client error with a clear message or error code, while retaining suitable sanitized diagnostic information on the server.

## Challenge: define a create-book response contract

Design a JSON request to create a book and a JSON response. Include the status and a header that helps the client locate the created resource. Ensure no internal persistence fields are exposed.

### Worked solution

Request:

```http
POST /api/books
Content-Type: application/json

{"title":"Dune","author":"Frank Herbert"}
```

Response:

```http
HTTP/1.1 201 Created
Location: /api/books/42
Content-Type: application/json

{"id":42,"title":"Dune","author":"Frank Herbert"}
```

The input DTO contains only allowed create fields. The service validates and persists the command. The output DTO selects public response fields. An MVC test should assert `201`, `Location`, and the response JSON, and verify that internal fields are absent.

## Key takeaways

- Message converters translate HTTP bytes to Java values and Java results back to bytes.
- `@RequestBody` reads a body; `@RestController` or `@ResponseBody` writes return values.
- `ResponseEntity` makes status and headers explicit.
- DTOs protect API contracts from persistence model changes and internal data exposure.
- `Content-Type` and `Accept` describe request and response format expectations.
- Test conversion and serialization through MVC infrastructure, not only by directly calling a method.

## Further reading

- [HTTP message conversion](https://docs.spring.io/spring-framework/reference/web/webmvc/message-converters.html)
- [Request and response bodies](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-methods/responsebody.html)
- [Spring MVC content negotiation](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-config/content-negotiation.html)
