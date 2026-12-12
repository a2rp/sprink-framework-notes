# Chapter 28: Capstone — Build a Library Catalog

This capstone combines the course concepts into one small application. The goal is not to create a production-ready library platform in one chapter. The goal is to build a complete, testable vertical slice and understand why each layer exists. Use the exact Spring Framework, Java, servlet, database, and Security versions supported by your chosen project.

## 1. Define the application behavior first

Build a Library Catalog API with these operations:

```text
GET    /api/books                 list books with bounded pagination
GET    /api/books/{id}            get one book
GET    /api/books?title=...       search by title
POST   /api/books                 create a book
PUT    /api/books/{id}            replace editable book fields
DELETE /api/books/{id}            delete a book
```

Rules:

- title and author are required and have maximum lengths;
- a book has a server-generated ID;
- clients cannot choose internal fields such as approval or audit state;
- a missing book returns a stable not-found response;
- create returns `201 Created` and a `Location` header;
- list size is capped;
- write operations require the appropriate authenticated permission;
- SQL and secrets never appear in API error responses.

Write these rules down before implementing routes. They become the acceptance criteria and test plan.

## 2. Project structure

Keep responsibilities in clear packages:

```text
example.library
  config/        Spring configuration and environment wiring
  web/           MVC controllers, request/response DTOs, advice
  catalog/       application service and domain rules
  persistence/   JDBC/JPA repository implementation and row mapping
  security/      security-specific configuration
```

The exact package names are flexible. The dependency direction should be stable:

```text
web adapter → catalog service → repository interface
                                  ↑
                         persistence adapter
```

The service depends on a repository contract. The JDBC or JPA implementation is selected by configuration. Web code does not execute SQL.

## 3. Create request and response types

```java
public record CreateBookRequest(
        @NotBlank @Size(max = 160) String title,
        @NotBlank @Size(max = 120) String author) {}

public record BookResponse(long id, String title, String author) {}
```

The record syntax requires a compatible Java version; use regular immutable classes otherwise. Add constraints to update inputs too. Keep `id` out of create input so the server owns identity. Use a response DTO rather than returning a persistence entity.

## 4. Define the repository boundary

```java
public interface BookRepository {
    Page<Book> findPage(String title, int page, int size);
    Optional<Book> findById(long id);
    Book insert(String title, String author);
    boolean replace(long id, String title, String author);
    boolean delete(long id);
}
```

`Page<Book>` is an application type that can include items and pagination metadata. The repository implementation can use Spring JDBC or JPA. The service should not depend on which one was selected.

For JDBC, use parameterized SQL and explicit row mapping. For JPA, map entities and relationships deliberately. Use a versioned migration to create a `books` table with a primary key and non-null title/author columns. Add a unique constraint only if the product actually requires uniqueness; do not invent constraints that the behavior does not promise.

## 5. Put business rules in the service

```java
@Service
class CatalogService {
    private final BookRepository books;

    CatalogService(BookRepository books) {
        this.books = books;
    }

    BookResponse findBook(long id) {
        Book book = books.findById(id)
                .orElseThrow(() -> new BookNotFoundException(id));
        return toResponse(book);
    }

    BookResponse create(CreateBookRequest request) {
        String title = request.title().trim();
        String author = request.author().trim();
        if (title.isEmpty() || author.isEmpty()) {
            throw new InvalidBookException("Title and author are required");
        }
        return toResponse(books.insert(title, author));
    }

    private BookResponse toResponse(Book book) {
        return new BookResponse(book.id(), book.title(), book.author());
    }
}
```

Request validation catches basic input shape; service validation protects business behavior for any caller. The service translates a missing record into an application-level exception. It does not create HTTP status codes.

## 6. Add the MVC adapter

```java
@RestController
@RequestMapping("/api/books")
class BookController {
    private final CatalogService catalog;

    BookController(CatalogService catalog) {
        this.catalog = catalog;
    }

    @GetMapping("/{id}")
    BookResponse find(@PathVariable long id) {
        return catalog.findBook(id);
    }

    @PostMapping
    ResponseEntity<BookResponse> create(
            @Valid @RequestBody CreateBookRequest request) {
        BookResponse created = catalog.create(request);
        URI location = URI.create("/api/books/" + created.id());
        return ResponseEntity.created(location).body(created);
    }
}
```

Add list/search/update/delete handlers using the same pattern. Use typed parameters, validate page bounds, and cap maximum page size in the service or a dedicated pagination policy. Build absolute links safely if required by the deployment context.

## 7. Centralize errors

Create a controller advice that maps application outcomes to a safe error DTO:

```java
@RestControllerAdvice
class ApiErrors {
    @ExceptionHandler(BookNotFoundException.class)
    ResponseEntity<ApiError> missing(BookNotFoundException failure) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
                .body(new ApiError("BOOK_NOT_FOUND", "Book was not found"));
    }
}
```

Map validation errors to `400`, state conflicts to `409`, and unexpected failures to a generic `500`. Keep the stack trace in protected logs with a request ID; never send it to the client.

## 8. Wire Spring and environment configuration

Use Java configuration or component scanning consistently. Register the repository implementation, service, controller, MVC converters, transaction manager if persistence needs one, and security chain. Externalize the database URL, credentials, service limits, and allowed origins. Fail startup when required settings are missing; never commit real passwords.

If using a plain Framework web deployment, register the `DispatcherServlet` and compatible servlet infrastructure. If using Spring Boot, let Boot own the server and its auto-configuration, while keeping the same application/service boundaries. Do not copy setup snippets from one style into the other without checking their assumptions.

## 9. Secure the write operations

Configure Spring Security so public reads follow the product rule and writes require authenticated identities with appropriate authorities. If books are user-owned, verify ownership in the service using the authenticated principal; never accept an `ownerId` as trusted request data. Keep CSRF enabled for cookie-authenticated browser flows. Configure CORS only for the actual frontend origin and do not treat it as authorization.

Test each role and ownership condition. A hidden delete button is not a security control.

## 10. Build the tests in layers

1. **Unit tests:** service trims values, rejects invalid business state, maps missing data, and delegates correctly using a fake repository.
2. **Repository integration tests:** SQL/JPA mappings, generated IDs, constraints, pagination, and transaction behavior against a test database.
3. **MVC tests:** routes, JSON conversion, validation, status codes, `Location`, error shape, and malformed bodies.
4. **Security tests:** anonymous access, reader permissions, librarian writes, and ownership enforcement.
5. **Context test:** verify selected configuration discovers the expected beans and starts with test properties.

Run the fastest focused test while developing, then run the complete suite before a release. Do not use a mock repository to claim database SQL has been tested.

## 11. Example API walkthrough

Create a book:

```http
POST /api/books
Content-Type: application/json

{"title":"Dune","author":"Frank Herbert"}
```

Successful response:

```http
HTTP/1.1 201 Created
Location: /api/books/42
Content-Type: application/json

{"id":42,"title":"Dune","author":"Frank Herbert"}
```

Invalid request response:

```http
HTTP/1.1 400 Bad Request
Content-Type: application/json

{"code":"VALIDATION_FAILED","message":"Check the submitted fields."}
```

Missing resource response:

```http
HTTP/1.1 404 Not Found
Content-Type: application/json

{"code":"BOOK_NOT_FOUND","message":"Book was not found"}
```

The response avoids internal exception details while giving clients a stable code.

## 12. Operational readiness

Before considering the capstone complete:

- set finite server, database, and outbound HTTP timeouts;
- bound list sizes, uploads, async queues, and cache size;
- configure safe logs and correlation IDs without secret values;
- test database migrations from an empty schema;
- define readiness and graceful shutdown behavior;
- verify security rules and headers;
- document configuration and local startup steps;
- build and test the same artifact type intended for deployment.

## Practice exercises with answers

### Exercise 1: locate a rule

Where should the rule “title cannot be blank” be checked, and why might it be checked in more than one place?

**Answer:** Validate the request DTO for clear user feedback and also enforce the domain/service invariant so callers outside HTTP cannot bypass it. The database can add a non-null constraint as a final integrity safeguard.

### Exercise 2: missing book

Which layer should decide that a missing book becomes a domain/application outcome, and which layer maps it to HTTP `404`?

**Answer:** The service/repository boundary identifies missing data and the service raises an application outcome. The MVC controller advice maps it to `404`.

### Exercise 3: protect ownership

The client sends `{ "ownerId": 7 }` when creating a book. What should the server do?

**Answer:** The request DTO should not accept `ownerId` as a trusted field. The service should derive owner identity from the authenticated security context.

### Exercise 4: right test for SQL

Which test verifies that a query has correct SQL and maps columns properly?

**Answer:** A repository integration test against a representative database. A unit test with a fake repository cannot verify SQL execution or row mapping.

### Exercise 5: page size

Why should the API cap `size` even when it validates that the input is a positive integer?

**Answer:** A very large positive size can cause expensive queries, huge responses, and memory pressure. Enforce a reasonable maximum.

## Extension challenges with worked answers

### Challenge A: add book availability

Add an availability field and a `POST /api/books/{id}/borrow` operation. Prevent two simultaneous requests from borrowing the same copy.

**Worked answer:** Model availability or active loan state in the database. In one transaction, perform an atomic conditional update or use a lock/constraint that allows only one active loan. If no row changes, return a conflict outcome. Record the loan in the same transaction. Test concurrent attempts using the real database behavior; an in-memory service check alone is not sufficient.

### Challenge B: add a remote cover service

The application calls a provider to find a cover image. Include a safe failure policy.

**Worked answer:** Hide the HTTP client behind a `CoverProvider` interface. Use a finite timeout, validate URL/provider data, translate provider errors, and retry only bounded transient GET failures. A book request can return without a cover only if the product allows that fallback. Do not let an arbitrary user URL trigger server-side requests without SSRF protection.

### Challenge C: cache public detail

Cache book detail reads but keep updates correct.

**Worked answer:** Cache a public response by book ID with bounded size and TTL. Evict the detail and dependent list/search caches after a successful committed update. Keep user-specific fields out of the shared value. Test a read hit, update invalidation, and security projection.

## Final capstone checklist

- [ ] Object graph uses constructor injection and clear layers.
- [ ] DTOs separate public input/output from persistence entities.
- [ ] Validation and business rules are enforced at the proper boundaries.
- [ ] SQL is parameterized or ORM queries are safely parameterized.
- [ ] Related writes have deliberate transaction boundaries.
- [ ] API methods, statuses, error codes, and pagination are documented.
- [ ] Authentication, authorization, CSRF/CORS, and ownership are tested.
- [ ] Unit, MVC, repository, security, and context tests cover important behavior.
- [ ] Configuration, logs, limits, migrations, health, and shutdown are reviewed.

## Key takeaways

- Build a vertical slice from request to response and database rather than writing every layer in isolation.
- Keep domain rules in services/domain code and HTTP translation in controllers/advice.
- Choose persistence and security implementations through clear boundaries.
- Test each layer at the smallest boundary that can prove its behavior.
- Treat security, operations, and migrations as part of the application, not cleanup work after coding.

## Further reading

- [Spring Framework reference](https://docs.spring.io/spring-framework/reference/)
- [Spring MVC](https://docs.spring.io/spring-framework/reference/web/webmvc.html)
- [Spring Security](https://docs.spring.io/spring-security/reference/)
