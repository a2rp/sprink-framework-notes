# Chapter 24: Testing Spring Core and MVC Applications

Tests give evidence that application behavior works. The best test is not always the one that starts the whole framework: use a plain unit test for ordinary Java behavior, a context test for wiring, and an integration test for framework/database boundaries. This chapter builds a practical test strategy for Spring Core and MVC applications.

## 1. What a test should prove

A good test has a clear claim, controlled inputs, and an assertion about observable behavior. Avoid tests that only repeat the implementation, such as asserting that a field has a particular annotation without checking what the application does.

A simple structure is:

```text
Arrange: create inputs and required collaborators
Act: invoke one operation
Assert: verify the expected result or effect
```

Tests should be repeatable. They should not depend on current time, test execution order, a public internet service, or data left by another run unless that dependency is intentionally part of the test.

## 2. Unit-test a service without Spring

If a service is ordinary Java and constructor-injected, create it directly:

```java
class CatalogServiceTest {
    @Test
    void returnsRepositoryCount() {
        BookRepository repository = () -> 3;
        CatalogService service = new CatalogService(repository);

        assertEquals(3, service.bookCount());
    }
}
```

This test runs quickly and isolates service behavior. A fake repository is useful when the behavior is simple; Mockito can be useful for verifying interactions or representing a collaborator with many methods. Do not mock every value object or domain class by default.

Test meaningful cases: success, missing data, invalid state, and collaborator failure. Keep each test focused enough that a failure explains what behavior broke.

## 3. Test dependency injection with a context test

When bean wiring is the behavior under test, start a Spring context:

```java
@ExtendWith(SpringExtension.class)
@ContextConfiguration(classes = TestConfiguration.class)
class CatalogContextTest {
    @Autowired
    CatalogService catalogService;

    @Test
    void serviceIsAvailableFromContext() {
        assertNotNull(catalogService);
    }
}
```

The Spring TestContext Framework integrates a test framework such as JUnit with context loading and dependency injection into the test. Context startup is more expensive than constructing one class directly; use it when the configuration matters.

For a tiny focused container test, `AnnotationConfigApplicationContext` in try-with-resources can also work. The TestContext Framework is more convenient for reusable test contexts and web/application integrations.

## 4. MVC test with standalone setup

`MockMvc` can call Spring MVC's request processing without starting an actual server. Standalone setup is useful for testing a controller with explicit test collaborators:

```java
class BookControllerTest {
    private MockMvc mvc;
    private CatalogService catalog;

    @BeforeEach
    void setUp() {
        catalog = mock(CatalogService.class);
        mvc = MockMvcBuilders.standaloneSetup(new BookController(catalog)).build();
    }

    @Test
    void findsBookAsJson() throws Exception {
        when(catalog.findBook(42L)).thenReturn(
                new BookResponse(42L, "Dune", "Frank Herbert"));

        mvc.perform(get("/api/books/42").accept(MediaType.APPLICATION_JSON))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.title").value("Dune"));
    }
}
```

Standalone setup exercises mapping and message conversion with a focused MVC setup, but it does not prove your full web configuration or component scan is correct.

## 5. MVC test with a web application context

When configuration, controller discovery, converters, advice, or interceptors matter, use a web application context:

```java
@ExtendWith(SpringExtension.class)
@WebAppConfiguration
@ContextConfiguration(classes = TestWebConfiguration.class)
class BookWebContextTest {
    @Autowired
    WebApplicationContext context;

    private MockMvc mvc;

    @BeforeEach
    void setUp() {
        mvc = MockMvcBuilders.webAppContextSetup(context).build();
    }

    @Test
    void rejectsMalformedRequest() throws Exception {
        mvc.perform(post("/api/books")
                .contentType(MediaType.APPLICATION_JSON)
                .content("{not valid json"))
                .andExpect(status().isBadRequest());
    }
}
```

The test configuration must provide the required services and MVC infrastructure. Keep the context as small as possible while still testing the configuration boundary you care about.

## 6. Test error contracts and security behavior

Test more than a happy path:

- missing resource returns the documented status and error code;
- malformed JSON and validation failures return safe client errors;
- unexpected exceptions do not reveal stack traces;
- unauthorized/forbidden calls are rejected;
- successful creation returns the documented status and `Location` header;
- field restrictions prevent over-posting.

Security tests should assert access is denied for the wrong identity, not merely that a security component exists. Use test identities and harmless credentials.

## 7. Database integration tests

A repository test should use a representative test database or a compatible embedded database for the behavior being checked. It can verify SQL, mappings, constraints, generated IDs, and transaction behavior. An embedded database may differ from production in SQL dialect, locking, and type semantics; critical production-specific behavior needs testing with the same database engine or a realistic containerized test.

Manage test data deliberately. Use transactions and rollback where appropriate, but remember that a rollback-based test does not prove committed behavior. Avoid fixed IDs or shared records that tests can overwrite.

## 8. Test transactions carefully

Spring tests can run inside a transaction that rolls back after the test. This helps cleanup but may hide the behavior of a real commit or make a background worker unable to see test data before commit. A scheduled/async operation may run in a different thread and transaction.

When testing transactional code, decide whether the test should verify rollback, commit visibility, or isolation. Use explicit commit scenarios only when required, and clean up safely. Do not assume a test transaction is identical to a web request transaction in production.

## 9. Testing reactive code

For a publisher such as `Mono` or `Flux`, a test must subscribe and assert emissions, errors, and completion. Reactor's `StepVerifier` provides a fluent way to do that:

```java
StepVerifier.create(service.findById(42L))
        .expectNextMatches(book -> book.id() == 42L)
        .verifyComplete();
```

WebFlux endpoint tests can use `WebTestClient` to exercise routing and conversion. Avoid blocking in a reactive test unless the specific test intentionally runs at a blocking boundary.

## 10. Test external HTTP clients with a controlled server

Do not call a real public provider from an ordinary unit test. Use a fake client for service behavior and a mock HTTP server for adapter behavior. Verify URI construction, query encoding, headers, serialization, status translation, timeout, and retry count. This keeps tests deterministic and prevents failures caused by internet outages or real credentials.

## 11. Test naming and maintenance

Use names that describe outcomes, such as `createRejectsBlankTitle` or `findReturns404WhenBookDoesNotExist`. Avoid brittle assertions on internal method call order unless order itself is part of the contract. Use test builders for large inputs, but do not create a new abstraction for a one-line value.

When a test fails, reproduce it alone and in the suite. A test that fails only after another test may rely on shared state, static data, port usage, test order, or non-clean database records.

## Exercises with answers

### Exercise 1: choose the test level

You want to verify that a service rejects an empty title using a fake repository. Which test level is simplest?

**Answer:** A plain unit test that constructs the service directly. Spring startup is unnecessary for this business rule.

### Exercise 2: verify controller configuration

You want to verify that a custom controller advice is loaded and maps a missing book to `404`. Which is more suitable: a direct method call or a web context `MockMvc` test?

**Answer:** A web context `MockMvc` test, because it verifies MVC exception handling and configuration.

### Exercise 3: SQL mapping

Can a mock of `JdbcTemplate` prove that a SQL query uses the correct column name in the production database?

**Answer:** No. A mock verifies interaction but does not execute the SQL. Use a repository integration test with a representative database.

### Exercise 4: rollback-based test

Does a test that always rolls back prove that a transaction successfully commits in production?

**Answer:** No. It verifies some behavior inside a test transaction but not the final committed outcome. Add a specific commit visibility test when that guarantee matters.

### Exercise 5: async test data

A test inserts a row in a rollback-only test transaction, then starts an async worker that cannot see it. Why?

**Answer:** The worker runs in a different thread and transaction context, and the uncommitted row may not be visible. Design a test that commits/setup data appropriately and cleans it afterward, or test the worker at a boundary that supplies committed inputs.

## Challenge: make a small test plan

For `POST /api/books`, plan tests for validation, service behavior, persistence, and error mapping. Assign each behavior to the smallest test boundary that can verify it.

### Worked solution

- Service unit test: blank-title/business rule rejection and mapping of service outcomes using a fake repository.
- MVC standalone or web-context test: JSON conversion, validation response, status code, response DTO, and `Location` header.
- Repository integration test: generated ID, SQL/entity mapping, and uniqueness constraint against a test database.
- Context test: custom service/repository wiring if the implementation selection is important.
- Security integration test: unauthenticated or unauthorized callers cannot create a book when the route is protected.

This plan avoids making every test start the entire application while still covering framework boundaries and persistence behavior.

## Key takeaways

- Use unit tests for Java behavior, context tests for wiring, and integration tests for framework/external boundaries.
- `MockMvc` exercises Spring MVC without a live network server; choose standalone or full context intentionally.
- Test errors, validation, security, and headers in addition to success.
- Repository tests need a real representative database to validate SQL and mapping.
- Reactive publishers need subscription-aware assertions.
- Keep external HTTP tests deterministic with fakes or controlled mock servers.

## Further reading

- [Spring TestContext Framework](https://docs.spring.io/spring-framework/reference/testing/testcontext-framework.html)
- [MockMvc](https://docs.spring.io/spring-framework/reference/testing/mockmvc.html)
- [Spring testing introduction](https://docs.spring.io/spring-framework/reference/testing.html)
- [Testing reactive code with Reactor](https://projectreactor.io/docs/test/release/api/)
