# Chapter 05: Component Scanning and Bean Scopes

So far, Java configuration has declared beans explicitly with `@Bean` methods. Component scanning is another way to discover application classes that Spring should manage. This chapter explains the common stereotype annotations, package boundaries, bean naming, and scopes that determine how instances are reused.

## 1. Stereotype annotations

Spring can detect classes annotated as components when their package is scanned. `@Component` is the general marker. More specific annotations communicate a class's role:

- `@Service` commonly marks application or business service classes.
- `@Repository` commonly marks persistence components and can participate in persistence exception translation.
- `@Controller` marks an MVC controller that can return views.
- `@RestController` is a convenient MVC stereotype for response-body-oriented endpoints.

These annotations help readers understand architectural intent. They do not automatically make a class's design good. A class annotated `@Service` still needs clear responsibilities and testable behavior.

```java
@Repository
class InMemoryBookRepository implements BookRepository {
    // storage implementation
}

@Service
class CatalogService {
    private final BookRepository repository;

    CatalogService(BookRepository repository) {
        this.repository = repository;
    }
}
```

When Spring scans the package containing these classes, it can register them as bean definitions and resolve the constructor dependency.

## 2. Configure scanning deliberately

An annotation configuration class can enable scanning:

```java
@Configuration
@ComponentScan(basePackages = "example.library")
class ApplicationConfiguration {
}
```

The base package is important. If it is too narrow, required components may not be found. If it is too broad, the context may discover unrelated classes or create beans from modules you did not intend to load. A conventional arrangement puts application code below a single root package, such as `example.library`, and scans that root.

In a multi-module or plugin application, you may use more than one scan base deliberately. Prefer explicit package names and tests that start the relevant context over scanning the entire classpath without a clear boundary.

## 3. Scanning versus explicit `@Bean` configuration

Component scanning is convenient for classes you own and that have a clear application role. `@Bean` methods are useful for third-party classes, custom construction, selecting implementations, or keeping integration choices in configuration.

These approaches can coexist, but avoid registering the same object twice through both scanning and explicit configuration. Duplicate definitions can produce confusing overrides or startup errors depending on configuration. Keep a simple rule:

- use stereotypes for ordinary application components;
- use configuration methods for objects whose construction needs explicit setup;
- register each logical component in one clear place.

## 4. Component names

Spring assigns a bean name to a scanned component. Often the simple class name is converted to a lower-camel name, but explicit names or custom naming rules can be used. Do not rely on names unless a design requires name-based selection; type-based constructor injection is generally easier to refactor.

```java
@Component("emailSender")
class SmtpEmailSender implements MessageSender { }
```

If multiple implementations share an interface, use a qualifier or explicit configuration as described in Chapter 04. Component scanning discovers candidates; it does not know which one is correct for every consumer.

## 5. Bean scopes

A **scope** describes how the container reuses or creates instances. The familiar default is `singleton`: one instance per bean definition within a container. Other scopes are available for specific needs.

### Singleton scope

```java
@Component
class CatalogService {
    // singleton is the common default
}
```

Most services, repositories, and stateless helpers are suitable as singletons. A shared singleton may serve many concurrent requests, so avoid storing request-specific mutable data in its fields.

Bad pattern:

```java
@Service
class GreetingService {
    private String currentUser; // unsafe shared request state

    String greet(String user) {
        currentUser = user;
        return "Hello " + currentUser;
    }
}
```

Two requests can interleave and overwrite `currentUser`. Keep temporary values local to the method:

```java
String greet(String user) {
    return "Hello " + user;
}
```

### Prototype scope

Prototype scope asks the container to create a new instance each time that bean is requested from the container. This can fit short-lived stateful helper objects, but it does not mean Spring manages every later detail as it does for a singleton. In particular, the application must understand who owns cleanup for resources created by prototype objects.

A singleton that directly receives a prototype bean during its own construction normally keeps that one injected instance. If a fresh prototype is needed for every operation, use an appropriate provider/factory abstraction rather than expecting constructor injection to magically repeat on every method call.

### Web scopes

In a web-aware context, request scope creates a bean for one HTTP request; session scope creates one for a user session. These scopes are useful only when the data really belongs to that lifetime. They require a web environment and cannot be freely used in a plain context without the relevant scope support.

Injecting a shorter-lived bean into a longer-lived singleton requires care. The singleton is created once, so direct injection may capture an instance at the wrong time. A scoped proxy or provider can defer resolution to the current request/session. Prefer passing request-specific data as method arguments when that keeps design simpler.

## 6. Choosing a scope

Ask: “How long should this state live, and who owns it?”

| Need | Likely approach |
|---|---|
| Stateless service used throughout the app | Singleton |
| New short-lived object per explicit factory request | Prototype or a plain Java factory |
| Data that belongs to one HTTP request | Request scope, if genuinely needed |
| Data associated with a logged-in session | Session scope, with careful security and lifecycle design |
| Temporary calculation state | Local variables, not a broader bean scope |

Do not choose prototype merely because you fear singleton state. A stateless singleton is often the simpler and more efficient design. Scope is not a substitute for correct ownership or thread-safety.

## 7. Component scanning example

Suppose packages are arranged like this:

```text
example.library
  ApplicationConfiguration.java
  catalog
    CatalogService.java
  storage
    JdbcBookRepository.java
```

Scanning `example.library` discovers both classes, while scanning only `example.library.catalog` does not discover the repository in `storage`. If `CatalogService` requires `BookRepository`, context startup can fail because the implementation was outside the scan.

When troubleshooting, inspect the implementation's package, scan root, active configuration, and any include/exclude filters. Adding another stereotype annotation to an already annotated class will not fix a package that is never scanned.

## 8. Testing scanning and scopes

A context test can verify that the intended configuration discovers the components:

```java
try (var context = new AnnotationConfigApplicationContext(ApplicationConfiguration.class)) {
    assertNotNull(context.getBean(CatalogService.class));
    assertNotNull(context.getBean(BookRepository.class));
}
```

For scope behavior, retrieve the same bean twice and compare identity when that is the behavior under test. Do not build application behavior around calling `getBean()` repeatedly; the test is demonstrating container semantics, not recommending service-locator usage.

For concurrency-sensitive singleton services, test the underlying method behavior with separate inputs and avoid mutable instance fields. A race-condition test is difficult to make deterministic, so design statelessness first and use appropriate concurrency tests where the risk warrants them.

## Exercises with answers

### Exercise 1: choose a stereotype

Which stereotype most clearly describes a class whose job is applying application rules before calling a repository?

**Answer:** `@Service` is the common choice for an application service. The annotation communicates role; constructor dependencies and method design still define its actual behavior.

### Exercise 2: missing scanned bean

`CatalogService` is found, but its `BookRepository` implementation is not. Name two configuration details to inspect.

**Answer:** Check the repository class's package relative to `@ComponentScan`'s base package, and check whether the class has a component stereotype or an explicit `@Bean` definition. Also review scan filters and active configuration.

### Exercise 3: state in singleton

Why should a singleton controller or service not store the current request's user's name in a mutable field?

**Answer:** Multiple requests can use the same instance concurrently, so one request may overwrite another's value. Keep request data local or pass it as an argument.

### Exercise 4: prototype in a singleton

A singleton is constructor-injected with a prototype object. Will that automatically create a new prototype each time the singleton calls a method?

**Answer:** No. The prototype is resolved when the singleton is constructed and that injected reference remains. Use a provider/factory when each operation needs a fresh instance.

### Exercise 5: request scope in a unit test

Why can a request-scoped bean fail to resolve in a plain `AnnotationConfigApplicationContext` test?

**Answer:** A plain context does not automatically provide an active web request or necessarily register web scopes. Use a web-aware test/context or redesign so request data is passed explicitly where appropriate.

## Challenge: make a service safely shared

Refactor a `SearchService` that stores `lastQuery` in a field. It is a singleton and handles concurrent requests. Make it safe without changing the bean to prototype scope.

### Worked solution

Remove the mutable `lastQuery` field. Accept the search text as a method parameter and keep any intermediate values local:

```java
@Service
final class SearchService {
    private final BookRepository repository;

    SearchService(BookRepository repository) {
        this.repository = repository;
    }

    List<Book> search(String query) {
        String normalized = query == null ? "" : query.trim();
        return repository.searchByTitle(normalized);
    }
}
```

Now calls do not overwrite shared per-request state. Add unit tests that call the service with different queries and verify that each query reaches the repository correctly. Singleton scope remains appropriate because the service's shared dependency is stable and the service stores no changing request data.

## Key takeaways

- Component scanning discovers marked classes in explicitly scanned packages.
- Stereotypes communicate common roles; they do not replace good class design.
- `@Bean` configuration remains useful for third-party objects and construction choices.
- Singleton is the normal scope for stateless shared services; request state should not live in singleton fields.
- Prototype and web scopes change object lifetime and ownership; they are not automatic fixes for mutable-state problems.
- A scope test may use container lookups, while normal application code should continue using injection.

## Further reading

- [Classpath scanning and managed components](https://docs.spring.io/spring-framework/reference/core/beans/classpath-scanning.html)
- [Bean scopes](https://docs.spring.io/spring-framework/reference/core/beans/factory-scopes.html)
- [Component stereotypes](https://docs.spring.io/spring-framework/reference/core/beans/classpath-scanning.html#beans-stereotype-annotations)
