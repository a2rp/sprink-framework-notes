# Chapter 04: Dependency Injection and Autowiring

Dependency injection (DI) means an object receives the collaborators it needs instead of finding or constructing them by itself. Spring can resolve those collaborators from the beans registered in its container. This chapter focuses on making dependencies visible, choosing the right injection style, and handling more than one candidate safely.

## 1. What is a dependency?

If `CatalogService` needs a repository to count books, the repository is a dependency:

```java
final class CatalogService {
    private final BookRepository repository;

    CatalogService(BookRepository repository) {
        this.repository = repository;
    }

    int bookCount() {
        return repository.count();
    }
}
```

The constructor states that a `CatalogService` cannot be created without a `BookRepository`. This is a **required dependency**. The `final` field cannot later be replaced accidentally, and ordinary Java tests can construct the service without Spring.

This is dependency injection even when a test supplies the dependency directly. Spring is one tool that can perform the injection automatically when it creates beans.

## 2. Constructor injection: the normal choice for required collaborators

With Java configuration, Spring can pass the repository into the constructor:

```java
@Bean
CatalogService catalogService(BookRepository repository) {
    return new CatalogService(repository);
}
```

With component scanning, a class can declare a constructor and be registered as a component:

```java
@Service
public class CatalogService {
    private final BookRepository repository;

    public CatalogService(BookRepository repository) {
        this.repository = repository;
    }
}
```

In supported modern Spring versions, a component with one constructor can have that constructor selected without an `@Autowired` annotation. You will still see `@Autowired` in examples and older code; the key design is that required collaborators are constructor parameters. If a class has multiple constructors and Spring needs guidance, annotate the intended injection constructor or define it explicitly in configuration.

Benefits of constructor injection:

- the object cannot be created in an incomplete state;
- required dependencies are visible at the call site;
- fields can be `final`;
- unit tests can construct the class using fakes;
- a very long constructor can reveal that the class has too many responsibilities.

## 3. Setter injection: for a genuinely optional or reconfigurable dependency

Setter injection supplies a dependency after construction:

```java
final class ReportService {
    private ReportExporter exporter;

    public void setExporter(ReportExporter exporter) {
        this.exporter = exporter;
    }
}
```

In Spring, a setter may be annotated or configured. This style can be useful when a dependency is truly optional or when a legacy design requires reconfiguration. It also means the object can exist before it is fully configured, so callers must handle the unset state correctly.

Do not make a required dependency optional merely to get the application to start. If every valid report operation needs an exporter, constructor injection describes the real contract more accurately.

## 4. Field injection: convenient syntax with hidden costs

You may encounter:

```java
@Autowired
private BookRepository repository;
```

This is field injection. It is concise, but the dependency is hidden from constructors and from ordinary Java construction. The field cannot be `final` in the usual field-injection pattern. A unit test often needs reflection or a Spring context just to provide the field. For these reasons, prefer constructor injection for application code. Field injection may still appear in tutorials or legacy code; understand it, but do not use brevity as the only design criterion.

## 5. Autowiring by type

When Spring creates a bean, it can find a matching bean to inject by type. If exactly one `BookRepository` bean exists, that is usually straightforward. If none exists, context creation fails because a required dependency cannot be satisfied. If multiple candidates exist, Spring needs a selection rule.

For example, two implementations may be registered:

```java
@Component
class MemoryBookRepository implements BookRepository { /* ... */ }

@Component
class JdbcBookRepository implements BookRepository { /* ... */ }
```

Now a constructor requesting `BookRepository` alone is ambiguous. It is better to decide at the configuration boundary which implementation should be used, or explicitly qualify the intended candidate.

## 6. Qualifiers and primary candidates

A qualifier narrows a type match:

```java
@Component("memoryBooks")
class MemoryBookRepository implements BookRepository { /* ... */ }

@Component("jdbcBooks")
class JdbcBookRepository implements BookRepository { /* ... */ }

@Service
class CatalogService {
    private final BookRepository repository;

    CatalogService(@Qualifier("jdbcBooks") BookRepository repository) {
        this.repository = repository;
    }
}
```

The qualifier says which candidate the service requires. In a larger application, custom qualifier annotations can communicate intent more clearly than arbitrary bean-name strings.

Another option is to mark a default candidate as primary in configuration. That makes it the default for unqualified injections, while a qualifier can still request another candidate. Use this only when “default” is a real application-wide rule. Do not mark everything primary to suppress ambiguity.

If two implementations are used for different roles, two narrow interfaces may express the design better than one overly broad interface with many conditionals.

## 7. Collections and map injection

Sometimes a component intentionally needs every implementation, such as a set of notification handlers:

```java
interface NotificationHandler {
    boolean supports(String channel);
    void send(String destination, String message);
}

final class NotificationService {
    private final List<NotificationHandler> handlers;

    NotificationService(List<NotificationHandler> handlers) {
        this.handlers = List.copyOf(handlers);
    }
}
```

Spring can inject a collection of beans matching the element type. This is appropriate when the design is explicitly a plugin or strategy list. Define ordering if behavior depends on order. If the code expected only one implementation, collection injection can hide a configuration mistake instead of resolving it.

## 8. Optional dependencies

For a dependency that is genuinely optional, state the optional nature in the API. For example, a service may accept a list of zero or more extension handlers, or configuration may choose a default no-op implementation. Java's `Optional<T>` can express an optional value at certain injection points, but optionality should be designed intentionally.

Often the simplest solution is a default implementation:

```java
final class NoOpAuditWriter implements AuditWriter {
    @Override
    public void record(String action) {
        // Auditing is disabled in this local example.
    }
}
```

Then the service always receives an `AuditWriter`, and it does not need `if (writer != null)` scattered throughout its methods. Do not use a no-op default for a security-critical dependency where silently doing nothing would be dangerous.

## 9. Circular dependencies are a design signal

Suppose `OrderService` depends on `InventoryService`, and `InventoryService` also depends on `OrderService`. Each object requires the other to be created first. Constructor injection makes this cycle apparent and container startup usually fails rather than producing a usable graph.

The preferred fix is to redesign the responsibilities. Extract a smaller collaborator, move coordination to a third service, publish an event, or invert one dependency through a narrow interface. Avoid using lazy lookup or setter injection just to hide a cycle unless the architecture genuinely requires deferred resolution. A cycle often means two classes know too much about each other.

## 10. Test without starting Spring

Constructor injection makes a focused unit test simple:

```java
@Test
void countComesFromRepository() {
    BookRepository fakeRepository = () -> 4;
    CatalogService service = new CatalogService(fakeRepository);

    assertEquals(4, service.bookCount());
}
```

The test creates a small fake implementation and checks the service behavior. No Spring context is necessary because this test does not verify Spring wiring. A separate context test can verify that the expected repository implementation is registered and injected.

If a class needs many mocks to test one simple behavior, examine whether it coordinates too many concerns. A class with ten required collaborators may be a sign to split responsibilities or introduce a well-named aggregate collaborator.

## Exercises with answers

### Exercise 1: choose injection style

`InvoiceService` cannot perform any useful operation without an `InvoiceRepository`. Which injection style best communicates this requirement?

**Answer:** Constructor injection. It makes the service impossible to construct without the repository and allows the field to be final.

### Exercise 2: resolve ambiguity

Spring finds both `MemoryBookRepository` and `JdbcBookRepository` for a `BookRepository` constructor parameter. Name two deliberate ways to resolve the choice.

**Answer:** Use a qualifier on the injection point or define a primary/default candidate. Explicit configuration that registers only the intended implementation is another valid design.

### Exercise 3: interpret a missing-bean error

The context reports that it cannot find a bean of type `PaymentGateway`. What should you check before adding `@Autowired`?

**Answer:** Check that an implementation is registered, its package is scanned or a configuration method defines it, the relevant configuration is loaded, and any profile or condition has not disabled it. `@Autowired` requests a dependency; it does not create an implementation by itself.

### Exercise 4: optional auditing

Auditing can be disabled in a local demo, but production must always record security-sensitive changes. Is a nullable audit writer a safe design?

**Answer:** Not without careful guarantees. A no-op writer can be appropriate for a local demo, but production configuration must ensure a real writer is selected, and failure to record a security-critical event must not be silently ignored.

### Exercise 5: diagnose a cycle

`AService` needs `BService`, and `BService` needs `AService`. What should you examine first?

**Answer:** Examine responsibilities and direction of dependencies. Extract shared work, introduce a coordinator, or use an event/abstraction so one service does not need the other directly. Do not first add lazy injection just to make startup succeed.

## Challenge: inject the right storage implementation

Register both `MemoryBookRepository` and `JdbcBookRepository`. Make `CatalogService` use the JDBC implementation while a `CatalogPreviewService` uses the in-memory implementation. Keep the dependency type as `BookRepository` in both services.

### Worked solution sketch

Give each repository a clear qualifier, such as `@Qualifier("jdbcBooks")` and `@Qualifier("memoryBooks")`, then apply the matching qualifier to the constructor parameter of each service. Alternatively, define named `@Bean` methods and use those names as qualifiers. The services still depend on the interface, not the implementation class. Add a context test that starts the configuration and verifies each service receives the intended repository behavior.

## Key takeaways

- Dependency injection supplies collaborators from outside the object that uses them.
- Constructor injection is the clearest default for required dependencies.
- Autowiring by type works naturally with one candidate; multiple candidates need intentional selection.
- Qualifiers, primary candidates, or narrower interfaces can express which implementation is appropriate.
- Collections of implementations are useful for deliberate plugin designs, not as a shortcut around ambiguity.
- Circular dependencies usually indicate responsibilities or dependency direction that should be reconsidered.

## Further reading

- [Dependencies and constructor injection](https://docs.spring.io/spring-framework/reference/core/beans/dependencies/factory-collaborators.html)
- [Annotation-based autowiring](https://docs.spring.io/spring-framework/reference/core/beans/annotation-config/autowired.html)
- [Using `@Qualifier`](https://docs.spring.io/spring-framework/reference/core/beans/annotation-config/autowired-qualifiers.html)
