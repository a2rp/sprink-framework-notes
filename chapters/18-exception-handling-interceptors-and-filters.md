# Chapter 18: Exception Handling, Interceptors, and Filters

Web applications need predictable behavior when an operation fails. Spring MVC can translate exceptions into HTTP responses, while servlet filters and MVC interceptors inspect or wrap request processing at different points. These are related tools, but their lifecycle and responsibilities are different.

## 1. Keep exception meaning in application code

A service can report a meaningful outcome using a domain/application exception:

```java
final class BookNotFoundException extends RuntimeException {
    BookNotFoundException(long id) {
        super("Book " + id + " was not found");
    }
}
```

The service can throw this when no matching book exists. The HTTP adapter decides how that outcome maps to a status and response format. This keeps the service from needing to construct servlet responses directly.

Do not throw a generic `RuntimeException` for every problem. Different failures need different handling: missing resource, invalid request, conflict, authorization denial, and unexpected infrastructure failure should not all appear identical.

## 2. Handle controller exceptions with `@ControllerAdvice`

`@ControllerAdvice` can centralize exception handling for a group of controllers:

```java
public record ApiError(String code, String message) {}

@RestControllerAdvice
class ApiExceptionHandler {
    @ExceptionHandler(BookNotFoundException.class)
    ResponseEntity<ApiError> handleMissingBook(BookNotFoundException exception) {
        ApiError body = new ApiError("BOOK_NOT_FOUND", "Book was not found");
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(body);
    }
}
```

`@RestControllerAdvice` combines controller advice with response-body behavior. It selects the exception type and constructs an API response. The public message is intentionally generic; the exception's internal message can contain identifiers or details that should not be exposed. Use a normal immutable class if the Java version does not support records.

For HTML pages, a controller advice can return a view or model instead. API and page errors have different response needs, so keep the output format appropriate to each boundary.

## 3. Define a stable error contract

A useful API error response usually has a stable machine-readable code and a human-readable message. Validation errors may include field paths and safe messages. Avoid returning:

- stack traces;
- SQL statements or database connection details;
- internal class names and package paths;
- access tokens, passwords, or raw request bodies;
- secrets in exception messages.

Log diagnostic detail on the server with an appropriate correlation ID and restricted access. Return enough information for the client to correct its request without giving an attacker an internal map of the system.

## 4. Map common outcomes to HTTP statuses

Common mappings include:

| Outcome | Typical status |
|---|---:|
| Resource created | `201 Created` |
| Read or update succeeded | `200 OK` |
| Delete succeeded with no response body | `204 No Content` |
| Malformed or invalid request | `400 Bad Request` |
| Missing or invalid authentication | `401 Unauthorized` |
| Authenticated caller lacks permission | `403 Forbidden` |
| Resource does not exist | `404 Not Found` |
| State conflict or uniqueness conflict | `409 Conflict` |
| Unsupported request media type | `415 Unsupported Media Type` |
| Unexpected server failure | `500 Internal Server Error` |

These are common patterns, not a substitute for documenting the API contract. Use consistent meanings across endpoints.

## 5. Handle validation errors separately

Validation and binding failures should be translated into a client error. For JSON APIs, the response might contain a code and a list of field issues:

```json
{
  "code": "VALIDATION_FAILED",
  "message": "Check the submitted fields.",
  "fieldErrors": [
    { "field": "title", "message": "Title is required." }
  ]
}
```

Build the error object from safe validation results. Do not copy arbitrary rejected values into the response or logs. Keep the code stable for clients; prose can evolve with localization and usability improvements.

## 6. Servlet filters

A servlet **filter** runs in the servlet container's filter chain and can run before and after the `DispatcherServlet`. Filters are appropriate for concerns that apply at the servlet boundary, such as request wrapping, low-level CORS handling in a configured design, or correlation IDs. Security frameworks also commonly use filter chains.

```java
public final class RequestIdFilter extends OncePerRequestFilter {
    @Override
    protected void doFilterInternal(HttpServletRequest request,
            HttpServletResponse response, FilterChain chain)
            throws ServletException, IOException {
        String requestId = UUID.randomUUID().toString();
        response.setHeader("X-Request-Id", requestId);
        chain.doFilter(request, response);
    }
}
```

The exact registration depends on the application and servlet environment. A filter must call the chain for normal processing and should handle response wrapping carefully. Do not log all headers blindly because authorization headers may contain secrets.

## 7. Spring MVC interceptors

A `HandlerInterceptor` participates in Spring MVC after a handler has been selected. It can run before the controller, after the controller returns, and after completion. This is useful for MVC-specific concerns such as timing or adding model information.

```java
class RequestTimingInterceptor implements HandlerInterceptor {
    @Override
    public boolean preHandle(HttpServletRequest request,
            HttpServletResponse response, Object handler) {
        request.setAttribute("startedAt", System.nanoTime());
        return true;
    }

    @Override
    public void afterCompletion(HttpServletRequest request,
            HttpServletResponse response, Object handler, Exception failure) {
        long started = (long) request.getAttribute("startedAt");
        long elapsed = System.nanoTime() - started;
        // Record a safe metric; avoid high-cardinality labels.
    }
}
```

Returning `false` from `preHandle` stops the handler chain; do this only when the interceptor has produced the appropriate response. An interceptor is not the best place to implement full authentication/authorization if a security framework provides a purpose-built filter chain.

## 8. Filter versus interceptor

| Question | Filter | MVC interceptor |
|---|---|---|
| Runs at which layer? | Servlet container | Spring MVC handler lifecycle |
| Can run before a handler is selected? | Yes | It runs as part of handler processing |
| Sees the selected MVC handler? | Not normally | Yes |
| Common use | Wrapping, correlation, servlet-wide concerns | MVC timing or handler-specific concerns |
| Security role? | Security frameworks commonly use filter chains | Not generally a full security boundary |

Choose based on the lifecycle point required, not on which API is shorter.

## 9. Exception flow and order

An exception from a controller or argument resolver can be handled by an exception resolver or controller advice. An exception in a filter occurs outside normal controller execution and may need filter-level handling. An exception from a background task has no HTTP request to receive an error response. Design error handling at the boundary where the failure occurs.

Avoid broad catch-and-continue behavior. If a filter catches an exception and writes a response, it should set a meaningful status and stop downstream processing. If it cannot safely recover, let the container or centralized error path handle it.

## 10. Testing error paths

Test that a missing resource maps to `404` with a stable error code, invalid input maps to `400`, and unexpected failures do not expose internal details. Test filters/interceptors separately or through MVC integration tests depending on their registration and ordering. Include the case that should pass through unchanged to ensure the extension is not blocking every request.

## Exercises with answers

### Exercise 1: choose a status

A book ID is syntactically valid but no resource exists. What status is commonly appropriate?

**Answer:** `404 Not Found`.

### Exercise 2: filter or interceptor?

You need an ID for every servlet request, including static assets and requests that do not map to an MVC controller. Which extension is more appropriate?

**Answer:** A servlet filter, because it runs at the servlet-container boundary before MVC handler selection.

### Exercise 3: protect error output

Why should an API not return the full exception stack trace to a caller?

**Answer:** It can expose implementation details, paths, SQL, internal hosts, or secrets and help an attacker. Log necessary detail securely and return a safe error contract.

### Exercise 4: authentication placement

Why is a custom MVC interceptor usually not a substitute for a dedicated security filter chain?

**Answer:** Security requires comprehensive handling at the request boundary, including paths and dispatches that may not pass through the expected MVC handler. A security framework's filter chain provides purpose-built authentication and authorization mechanisms.

### Exercise 5: background failure

A scheduled task throws an exception. Can `@ControllerAdvice` return a `500` response for it?

**Answer:** No. A scheduled task has no HTTP request/response. Handle and monitor the failure in the job execution boundary.

## Challenge: build a safe error policy

Define behavior for a missing book, invalid title, unavailable database, and unexpected exception. Include status, public error code/message, and what to log.

### Worked solution

- Missing book: `404`, code `BOOK_NOT_FOUND`, safe message; log at an appropriate diagnostic level if useful.
- Invalid title: `400`, code `VALIDATION_FAILED`, safe field errors; do not log the full body by default.
- Database unavailable: a server-side failure response such as `503` when the application can accurately identify temporary unavailability, otherwise a generic `500`; log the exception with a request/correlation ID and no credentials.
- Unexpected exception: `500`, code `INTERNAL_ERROR`, generic message; retain a stack trace in protected server logs and alert based on operational policy.

Keep status semantics consistent and never tell clients that a write succeeded when its outcome is unknown. If a timeout occurred after a write request, design idempotency or a status lookup path so the client can recover safely.

## Key takeaways

- Application exceptions describe outcomes; the web boundary maps them to HTTP responses.
- `@ControllerAdvice` centralizes controller exception mapping.
- Error responses should be stable and useful without revealing internals.
- Filters run at the servlet boundary; interceptors participate in MVC handler processing.
- Use security-specific infrastructure for authentication and authorization.
- Background jobs need their own error handling because there is no HTTP response.

## Further reading

- [Spring MVC exception handling](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-exceptionhandler.html)
- [Servlet filters in Spring MVC](https://docs.spring.io/spring-framework/reference/web/webmvc/filters.html)
- [MVC interceptors](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-config/interceptors.html)
