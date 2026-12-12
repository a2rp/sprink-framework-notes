# Chapter 15: MVC Controllers, Routes, and Request Data

A controller is the web boundary between an HTTP request and application behavior. Spring MVC maps a request's method and path to a controller method, resolves input values, and interprets the return value. A good controller remains small: it translates web input, calls an application service, and selects a response.

## 1. `@Controller` and `@RestController`

`@Controller` marks a class as an MVC controller. Its methods often return view names and model data. `@RestController` is a convenience stereotype for controllers whose return values are written to the response body by default. Use it for JSON-oriented APIs; use `@Controller` for server-rendered view flows or mixed behavior with explicit annotations.

```java
@RestController
@RequestMapping("/api/books")
class BookController {
    private final CatalogService catalog;

    BookController(CatalogService catalog) {
        this.catalog = catalog;
    }

    @GetMapping
    List<BookResponse> list() {
        return catalog.listBooks();
    }
}
```

The class-level mapping supplies a shared path prefix. The method-level `@GetMapping` handles a GET request at `/api/books`. The controller does not construct the service; Spring injects it.

## 2. Match a resource identifier with a path variable

```java
@GetMapping("/{id}")
BookResponse find(@PathVariable long id) {
    return catalog.findBook(id);
}
```

`GET /api/books/42` binds the path segment `42` to the `id` parameter. The target type matters: if the value cannot be converted to a `long`, Spring reports a request-binding problem. The application must separately decide what happens when the number is valid but no book exists.

Path variables are useful for identifying a particular resource. Use descriptive names, and avoid encoding complex filters into a path when query parameters are clearer.

## 3. Query parameters

Query parameters are useful for optional filters, search, pagination, and sorting:

```java
@GetMapping("/search")
List<BookResponse> search(
        @RequestParam String title,
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "20") int size) {
    return catalog.search(title, page, size);
}
```

The request could be `GET /api/books/search?title=earthsea&page=0&size=10`. Spring converts the text values to typed parameters. Validate ranges after conversion; for example, `size=-10` is a valid integer but usually an invalid page size.

An optional parameter can be declared explicitly:

```java
@RequestParam(required = false) String author
```

Optionality should match the API contract. If a missing value has a sensible default, use `defaultValue`; if it changes the meaning of the operation, make the behavior explicit in the service.

## 4. Request headers

Use `@RequestHeader` for values supplied in headers, such as a correlation ID or a content negotiation value:

```java
@GetMapping("/status")
StatusResponse status(@RequestHeader("X-Request-Id") String requestId) {
    return new StatusResponse(requestId, "ready");
}
```

Do not trust a client-supplied header as proof of identity or permission. Authentication should be handled by an appropriate security mechanism. A correlation ID can be validated and echoed for support, but should not carry secret data.

## 5. Request parameters and path variables are different

Compare:

```text
GET /api/books/42?includeAuthor=true
```

`42` is a path variable identifying the book. `includeAuthor` is a query parameter controlling a representation choice. Use consistent URL design so clients can predict how to address resources.

## 6. Select an HTTP method

Common mappings include:

```java
@GetMapping       // read
@PostMapping      // create or submit a command
@PutMapping       // replace a resource representation
@PatchMapping     // apply a partial change
@DeleteMapping    // remove a resource
```

HTTP method semantics matter for clients, caches, retries, and tools. A GET handler should not perform a destructive state change. A write operation should define its response status and whether repeating the same request is safe. Do not use a method annotation as a substitute for authorization.

## 7. A small resource controller

```java
@RestController
@RequestMapping("/api/books")
class BookController {
    private final CatalogService catalog;

    BookController(CatalogService catalog) {
        this.catalog = catalog;
    }

    @GetMapping
    List<BookResponse> list() {
        return catalog.listBooks();
    }

    @GetMapping("/{id}")
    BookResponse find(@PathVariable long id) {
        return catalog.findBook(id);
    }

    @GetMapping("/search")
    List<BookResponse> search(@RequestParam String title) {
        return catalog.searchByTitle(title);
    }
}
```

This example only shows route and input mapping. `BookResponse` is a response DTO; the controller should not expose a database entity by accident. The service owns application rules such as normalizing a search term or translating missing data into a domain outcome.

When mappings overlap, make them unambiguous. Spring can match by path, method, request parameters, headers, and media types. Avoid relying on subtle ordering among overlapping catch-all routes.

## 8. Return views from `@Controller`

A server-rendered method can add values to a `Model` and return a logical view name:

```java
@Controller
class BookPageController {
    private final CatalogService catalog;

    BookPageController(CatalogService catalog) {
        this.catalog = catalog;
    }

    @GetMapping("/books")
    String page(Model model) {
        model.addAttribute("books", catalog.listBooks());
        return "books/list";
    }
}
```

A configured view resolver maps `books/list` to the corresponding template. The framework does not automatically make an arbitrary string a valid HTML page; the template engine and view configuration must be present.

## 9. Keep controllers thin

Controllers should not run SQL, contain large business workflows, or own persistence entities directly. A useful division is:

- controller: bind request data and choose HTTP response behavior;
- service: apply business rules and coordinate a use case;
- repository: read and write data;
- DTO: define input/output shape.

This division makes the same business operation callable from a scheduled job or another adapter without simulating an HTTP request. It also makes each layer easier to test.

## 10. Common mapping problems

- **Route returns 404:** inspect path prefix, HTTP method, scan configuration, and exact trailing slash behavior for the chosen setup.
- **Type conversion fails:** check the target argument type and incoming text; return a clear client error.
- **Ambiguous mapping:** simplify overlapping patterns or distinguish them with path, method, parameter, or media conditions.
- **Null optional value:** model optionality explicitly and do not assume a missing request parameter is an empty string.
- **GET changes data:** move the state-changing operation to an appropriate write method.
- **Controller contains SQL or many rules:** move persistence into a repository and use-case rules into a service.

## Exercises with answers

### Exercise 1: path or query?

In `/api/books/42?sort=title`, which part identifies the book and which part controls listing/display behavior?

**Answer:** `42` is the path variable identifying the book. `sort=title` is a query parameter.

### Exercise 2: choose the mapping

Which method mapping should normally handle a read-only request for all books?

**Answer:** `@GetMapping`, because the operation reads a representation and should not change state.

### Exercise 3: typed conversion

The request sends `page=abc` to a method parameter of type `int`. What stage fails?

**Answer:** Request argument conversion fails because `abc` cannot be converted to an integer. A numeric but negative page would convert and then need validation.

### Exercise 4: controller responsibility

Should a controller decide whether an inventory count is sufficient to place a bulk order?

**Answer:** No. The service/domain layer should apply that business rule. The controller should translate the HTTP request and response.

### Exercise 5: read safety

Why should a `GET /books/42` handler not delete the book as a side effect?

**Answer:** GET is expected to be a safe read operation. Clients, crawlers, caches, or prefetchers may issue GET requests, and a destructive side effect would violate expectations and risk accidental data loss.

## Challenge: design a set of book routes

Define controller mappings to list books, fetch one by ID, search by title, and delete one by ID. State the likely HTTP methods and identify which operation should call a service.

### Worked solution sketch

```java
@RestController
@RequestMapping("/api/books")
class BookController {
    @GetMapping
    List<BookResponse> list() { ... }

    @GetMapping("/{id}")
    BookResponse find(@PathVariable long id) { ... }

    @GetMapping("/search")
    List<BookResponse> search(@RequestParam String title) { ... }

    @DeleteMapping("/{id}")
    void delete(@PathVariable long id) { ... }
}
```

All four methods should delegate to `CatalogService`. The service decides missing-book behavior and deletion rules. A complete API should also define status codes and error responses; the delete method may return `204 No Content` after success, which is handled in a later REST chapter.

## Key takeaways

- Controllers are HTTP adapters: they map routes, receive typed input, call services, and select response behavior.
- Use path variables for resource identity and query parameters for filters or options.
- Match HTTP methods to operation semantics; GET should remain a safe read.
- `@Controller` commonly supports views, while `@RestController` writes return values to the response body.
- Keep business rules and SQL out of controller methods.
- Test exact method/path behavior and invalid parameter conversion at the MVC boundary.

## Further reading

- [Annotated controllers](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller.html)
- [Mapping requests](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-requestmapping.html)
- [Method arguments](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-methods/arguments.html)
