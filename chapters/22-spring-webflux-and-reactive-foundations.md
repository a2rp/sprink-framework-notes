# Chapter 22: Spring WebFlux and Reactive Foundations

Spring WebFlux is Spring's reactive web stack. It supports asynchronous, non-blocking request processing and uses reactive types to represent values that may arrive later. Reactive code is a different programming model, not a magic switch that makes blocking code non-blocking.

## 1. Why a reactive model exists

In a traditional blocking request, a thread may wait while a database or remote service responds. Non-blocking I/O lets a thread work on other tasks while waiting for an operation to complete. This can help applications with many concurrent connections and I/O-heavy work when the entire dependency path supports non-blocking behavior.

Reactive applications also introduce concepts such as publishers, subscriptions, demand, asynchronous error propagation, cancellation, and composition. They can be harder to debug and reason about. Use them when the workload and team justify the complexity.

## 2. `Mono` and `Flux`

Reactor's common publisher types are:

- `Mono<T>`: zero or one value of type `T`, followed by completion or an error.
- `Flux<T>`: zero to many values of type `T`, followed by completion or an error.

```java
Mono<String> oneTitle = Mono.just("Dune");
Flux<String> titles = Flux.just("Dune", "Kindred", "Earthsea");
Mono<String> empty = Mono.empty();
```

These are publishers, not ordinary values. Creating one does not necessarily execute the work immediately. The work typically proceeds when a subscriber requests data, and framework adapters subscribe as part of handling a request.

## 3. Transform and compose publishers

`map` transforms a value synchronously:

```java
Mono<String> normalized = Mono.just("  Dune  ")
        .map(String::trim)
        .map(String::toUpperCase);
```

`flatMap` composes a function that itself returns a publisher:

```java
Mono<BookResponse> response = bookRepository.findById(id)
        .flatMap(book -> authorService.find(book.authorId())
                .map(author -> toResponse(book, author)));
```

If a method already returns a publisher, `flatMap` combines the asynchronous operation without creating a nested `Mono<Mono<T>>`. Use `map` for a plain transformation and `flatMap` for publisher-returning work.

Avoid calling `.block()` in a reactive request path. Blocking can tie up an event-loop thread and defeat the non-blocking design. If a legacy blocking dependency must be called, isolate it on an appropriate bounded scheduler and understand the capacity limit; better still, use a non-blocking integration for the end-to-end path.

## 4. A WebFlux controller

```java
@RestController
@RequestMapping("/api/books")
class ReactiveBookController {
    private final ReactiveCatalogService catalog;

    ReactiveBookController(ReactiveCatalogService catalog) {
        this.catalog = catalog;
    }

    @GetMapping("/{id}")
    Mono<BookResponse> find(@PathVariable long id) {
        return catalog.findById(id);
    }

    @GetMapping
    Flux<BookResponse> list() {
        return catalog.findAll();
    }
}
```

The handler returns a publisher; WebFlux subscribes as part of serving the response. An API with unbounded data should not return an endless stream without an explicit streaming contract, limits, and client cancellation policy. For ordinary collections, use paging even in a reactive app.

## 5. Error signals

Reactive errors travel through the publisher pipeline. Operators such as `onErrorMap` can translate a lower-level error to a meaningful application error; `onErrorResume` can provide a fallback when that fallback is correct.

```java
Mono<Book> result = repository.findById(id)
        .switchIfEmpty(Mono.error(new BookNotFoundException(id)))
        .onErrorMap(DatabaseException.class,
                failure -> new CatalogUnavailableException(failure));
```

Do not convert every error to an empty publisher. That can make a failed database call look like a missing book. Map errors only when you know what they mean, and preserve the cause for diagnostics.

## 6. Backpressure and cancellation

Reactive Streams supports demand: a subscriber can request a certain amount of data, and a publisher should respect that demand when possible. This is called backpressure. It helps coordinate producers and consumers but does not automatically protect every system; buffers, operators, or external clients can still overwhelm memory if unbounded.

Cancellation can occur when a client disconnects or loses interest. A well-designed reactive chain should stop unnecessary work when cancellation propagates. Side effects that already happened cannot necessarily be undone, so writes still need transaction and idempotency design.

## 7. WebFlux versus MVC

| Area | Spring MVC | Spring WebFlux |
|---|---|---|
| Primary model | Servlet request handling, commonly imperative | Reactive streams and non-blocking I/O |
| Return style | Objects, `ResponseEntity`, views | Often `Mono`/`Flux` publishers |
| Best fit | General web apps and blocking libraries | High-concurrency I/O paths using non-blocking dependencies |
| Learning cost | Familiar synchronous control flow | Operators, subscriptions, backpressure, cancellation |

Both frameworks support controllers and functional endpoints. WebFlux can run with different server setups; the chosen runtime should match the project and deployment. Avoid placing the two web stacks in one application without a deliberate architecture.

## 8. Data access compatibility

Traditional JDBC and JPA are blocking APIs. Wrapping their calls in `Mono` does not make the database access non-blocking. Reactive relational database access often uses a different integration such as R2DBC, with different transaction and repository APIs. A reactive service must be honest about any blocking components in its dependency chain.

Do not mix a reactive web layer with a blocking persistence stack without understanding where blocking occurs, how threads are bounded, and what load is expected. A straightforward MVC application with JPA can be a better design than a half-reactive application.

## 9. Functional endpoints

WebFlux also supports functional routes using `RouterFunction` and handler functions. This can make route composition explicit, but it is a different style from annotated controllers. Choose one style consistently for a feature unless there is a clear reason to mix them. Functional route examples are useful for compact services or libraries; annotated controllers may be easier for teams already using MVC annotations.

## 10. Testing reactive code

Use reactive-aware test tools such as `StepVerifier` to subscribe and assert emissions, completion, and errors:

```java
StepVerifier.create(Mono.just("Dune"))
        .expectNext("Dune")
        .verifyComplete();
```

An MVC-style direct assertion may miss publisher behavior if it never subscribes. WebFlux integration tests can use `WebTestClient` to exercise routing, conversion, and response behavior. Chapter 24 covers test selection.

## Exercises with answers

### Exercise 1: choose the publisher

Which type represents zero or one book: `Mono<Book>` or `Flux<Book>`?

**Answer:** `Mono<Book>` represents zero or one book. `Flux<Book>` represents zero to many books.

### Exercise 2: choose `map` or `flatMap`

A function turns a string into an uppercase string. A second function receives an ID and asynchronously returns `Mono<Book>`. Which operator fits each?

**Answer:** Use `map` for the uppercase transformation because it returns a plain string. Use `flatMap` for the lookup because it returns another publisher.

### Exercise 3: `.block()` in a handler

Why is `repository.findById(id).block()` in a WebFlux request handler a concern?

**Answer:** It blocks the request-processing thread and can undermine non-blocking scalability, especially if it blocks an event-loop thread. Compose publishers instead or isolate unavoidable blocking work on a bounded worker scheduler.

### Exercise 4: reactive wrapper

Does `Mono.fromCallable(() -> jdbcTemplate.query(...))` make JDBC non-blocking by itself?

**Answer:** No. The JDBC call remains blocking. It may be moved to a worker scheduler, but that is thread isolation rather than non-blocking database I/O.

### Exercise 5: choose a web model

An ordinary internal CRUD app uses JPA and has moderate traffic. Is there a rule that it must use WebFlux?

**Answer:** No. Spring MVC with JPA is often simpler. Choose WebFlux when the workload and dependency stack benefit from its reactive model.

## Challenge: compose a reactive endpoint without blocking

Implement a service flow that finds a book by ID, then loads its author asynchronously and returns a response DTO. If no book exists, emit a `BookNotFoundException`. Do not call `.block()`.

### Worked solution sketch

```java
Mono<BookResponse> findBook(long id) {
    return bookRepository.findById(id)
            .switchIfEmpty(Mono.error(new BookNotFoundException(id)))
            .flatMap(book -> authorRepository.findById(book.authorId())
                    .map(author -> new BookResponse(
                            book.id(), book.title(), author.name())));
}
```

The repository methods return publishers. `switchIfEmpty` handles absence, and `flatMap` composes the asynchronous author lookup. Test a found book, missing book, and author error with `StepVerifier`; an integration test should verify the real reactive data adapter if persistence behavior matters.

## Key takeaways

- `Mono` represents zero/one result; `Flux` represents zero/many.
- Reactive values are publishers that require subscription and propagate completion/errors.
- Use `map` for synchronous transformations and `flatMap` for asynchronous publisher composition.
- Blocking JDBC/JPA calls remain blocking when wrapped in reactive types.
- Backpressure and cancellation need bounded resource design; they are not automatic protection from every overload.
- Choose WebFlux only when an end-to-end reactive design provides enough value to justify its complexity.

## Further reading

- [Spring WebFlux reference](https://docs.spring.io/spring-framework/reference/web/webflux.html)
- [Reactive libraries and `Mono`/`Flux`](https://projectreactor.io/docs/core/release/reference/)
- [Reactive Streams specification](https://www.reactive-streams.org/)
