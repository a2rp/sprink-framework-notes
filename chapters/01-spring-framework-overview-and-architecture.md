# Chapter 01: Spring Framework Overview and Architecture

Spring Framework is a set of Java libraries and programming models for building applications. It gives applications reusable infrastructure for creating objects, connecting their collaborators, handling web requests, accessing data, managing transactions, and testing integrated behavior. Spring does not replace Java. Your classes still contain the domain rules; the framework helps organize and connect those classes.

## 1. The problem Spring helps solve

Imagine a small catalog application with a web endpoint, business rules, and a database. Without a framework, each part might construct the next part directly:

```java
final class CatalogController {
    private final CatalogService service = new CatalogService(
            new JdbcBookRepository(createDatabaseConnection()));
}
```

Now the controller decides how to create the service, the service's storage implementation, and the database connection. The code is coupled to these construction choices. It is difficult to replace the database repository in a unit test or change connection settings without editing application classes.

Spring gives us a container that can construct objects and supply their dependencies. The application classes declare what they need, and configuration describes which implementations should be assembled. This is called **inversion of control**: the application no longer controls every construction step itself.

The purpose is not to put annotations on every class. The purpose is clearer boundaries, replaceable implementations, and reusable infrastructure. A plain Java class can be a Spring-managed component without extending a framework base class.

## 2. Framework, library, and application code

A **library** is code your program calls directly. A **framework** often calls your code at defined extension points. For example, your controller method does not poll the network for requests; Spring MVC receives a request and invokes the matching handler method. Your service remains a normal Java object with application behavior, while Spring manages when and how it is created.

Keep these areas distinct:

- **Domain/application code:** rules such as “a book title cannot be blank” or “only an available copy can be borrowed.”
- **Framework infrastructure:** object assembly, web dispatch, transaction coordination, conversion, and integration hooks.
- **External systems:** databases, message brokers, file stores, and remote services.

A good design lets the core rule be understandable without reading framework internals. For instance, a `BorrowingService` should express borrowing policy. A repository should handle persistence. A web controller should translate an HTTP request into a service call and translate the result into a response.

## 3. The container is a central Spring idea

The Spring IoC container creates and manages objects called **beans**. The container receives configuration metadata, creates beans, supplies dependencies, and can provide lifecycle callbacks. The `ApplicationContext` is a commonly used container interface that also provides application events, message resolution, and resource loading.

At a high level:

```text
configuration metadata
        ↓
Spring container creates beans
        ↓
container supplies dependencies
        ↓
application uses assembled objects
```

For example, `CatalogService` may need a `BookRepository`. Spring creates a repository bean and gives it to the service's constructor. The controller then receives the service. Later chapters explain exact configuration and injection; for now, remember that a bean is an object managed by the container.

## 4. A small architecture example

Start with a contract and two application classes:

```java
public interface BookRepository {
    int count();
}

public final class CatalogService {
    private final BookRepository repository;

    public CatalogService(BookRepository repository) {
        this.repository = repository;
    }

    public int bookCount() {
        return repository.count();
    }
}
```

The service does not know whether books are stored in memory, a relational database, or a remote source. A configuration class can select and assemble an implementation:

```java
@Configuration
public class CatalogConfiguration {
    @Bean
    BookRepository bookRepository() {
        return new InMemoryBookRepository();
    }

    @Bean
    CatalogService catalogService(BookRepository repository) {
        return new CatalogService(repository);
    }
}
```

The method parameter `BookRepository repository` asks Spring for a matching bean. `@Bean` marks the returned object as a bean definition; `@Configuration` marks the class as a source of bean definitions. Exact imports and dependency setup depend on the project, and later chapters explore them in detail.

If we later add `JdbcBookRepository`, configuration can return that implementation instead. The service's business method does not need to change. For a unit test, we can instantiate it with a tiny fake:

```java
BookRepository fake = () -> 3;
CatalogService service = new CatalogService(fake);
assert service.bookCount() == 3;
```

This shows two benefits at once: dependencies are visible in the constructor, and the service can be tested without starting Spring or connecting to a database.

## 5. Major Spring Framework areas

The Framework is modular. You do not need every module in every application.

### Core container and context

The `spring-core`, `spring-beans`, and `spring-context` areas provide foundational utilities, bean creation, dependency injection, configuration, events, resource access, and the application context. This is the base for many other features.

### AOP

Aspect-oriented programming helps express behavior that applies across many operations, such as method-level transactions or carefully scoped tracing. Spring AOP commonly uses proxies around objects. AOP should solve a cross-cutting concern; it should not hide ordinary business logic.

### Data access and transactions

Spring provides abstractions and integration support around JDBC, ORM technologies, and transaction management. It can reduce repetitive resource-management code while letting applications use standard database APIs. It does not remove the need to understand SQL, schema design, transaction boundaries, or database behavior.

### Spring Web MVC

Spring MVC is the servlet-based web framework. A front controller named `DispatcherServlet` coordinates request mapping, handler invocation, argument resolution, response conversion, and related web features. It supports server-rendered views and REST-style APIs.

### Spring WebFlux

Spring WebFlux is the reactive web stack. It is designed around non-blocking request handling and reactive types. It is useful when an application has a reason to use a reactive approach, such as composing non-blocking I/O. It is not automatically faster or simpler for every application. Do not mix blocking database calls into a reactive pipeline and assume they become non-blocking.

### Testing support

Spring's test support helps verify application wiring and framework integrations. A focused service unit test usually does not need a container. An integration test can load a context to verify configuration or test an MVC request path. Choose the smallest test environment that gives confidence in the behavior you care about.

## 6. Spring Framework versus Spring Boot

Spring Framework supplies core components and modules. Spring Boot builds on Spring Framework and adds conventions and tools for creating and operating applications, including auto-configuration, starter dependencies, externalized settings, and convenient executable packaging.

This difference matters when studying. A Boot application can auto-configure a web server and many beans from the dependencies present. A plain Framework application may require you to configure the application context and web infrastructure explicitly. Both use core Spring concepts such as beans and dependency injection. Neither approach changes what a constructor or a Java object means.

Use Boot when its conventions help you start and operate an application. Study Framework internals when you need to understand the underlying container, customize infrastructure, or work in an application that configures Spring directly. The topics in these notes transfer between both styles, but setup snippets must match your chosen project.

## 7. A request through the layers

For an MVC application, a typical request can follow this path:

```text
HTTP client
  → servlet container
  → DispatcherServlet
  → controller method
  → application service
  → repository / external system
  → response object
  → HTTP message conversion
  → HTTP response
```

Each arrow is a boundary where data may need to be checked or translated. The controller handles web concerns. The service applies application rules. The repository handles persistence. The response conversion turns a Java representation into a wire format such as JSON. This separation helps tests target one responsibility and helps errors be reported at the correct boundary.

## 8. How to learn Spring without memorizing annotations

When you see an annotation, ask four questions:

1. Which object or method is it describing?
2. Which framework subsystem reads it?
3. What runtime behavior does it request?
4. How can I test that behavior?

For example, `@Bean` is read by Spring configuration processing. It describes a method whose result should be managed by the container. It lets the container create or retrieve the returned object as a bean. A context test can verify the bean exists; a unit test can still test the object without that annotation.

This approach is more durable than memorizing a list. Framework APIs evolve, but understanding ownership, object lifecycle, and boundaries helps you interpret new features.

## Exercises with answers

### Exercise 1: find the coupling

`OrderService` creates `new JdbcOrderRepository()` inside its constructor. What is one testing or maintenance problem this can cause?

**Answer:** The service is tied to a specific persistence implementation. A unit test cannot easily provide a fake repository, and changing storage requires changing the service. Supplying a `OrderRepository` through the constructor makes the dependency replaceable.

### Exercise 2: select the responsible layer

Where should the rule “a loan period must be between one and thirty days” usually live: a controller, a service, or a repository?

**Answer:** The application service or a domain object is the natural home because it is a business rule. A controller can validate request shape, and a repository persists data, but the rule should remain enforced even when the service is called from a non-web entry point.

### Exercise 3: Framework or Boot?

Which product adds conventions such as auto-configuration on top of core Spring libraries?

**Answer:** Spring Boot builds on Spring Framework and provides application setup and operational conventions. Core Spring Framework provides the container and modules such as Spring MVC.

### Exercise 4: identify a bean

In a Spring application, is every Java object automatically a bean?

**Answer:** No. A bean is an object registered with and managed by the container. Some objects are created by Spring configuration or component scanning; objects created directly with `new` are not automatically container-managed.

### Exercise 5: choose a test type

You want to check that `CatalogService` returns a count from its repository. The business method has no Spring-specific behavior. What is the simplest test style?

**Answer:** A plain unit test. Construct the service with a small fake repository and assert the result. Loading a full Spring context would add setup without testing anything essential in this behavior.

## Challenge: explain your own application path

Draw or write the path taken by a “create book” operation in a web application. Identify one responsibility for the controller, service, repository, and framework. Then identify one test for each boundary.

### Worked solution

```text
POST /books JSON
  → Spring MVC maps and converts request
  → controller checks/receives the create DTO
  → service applies rules and coordinates work
  → repository stores the book
  → service returns the created result
  → controller returns a response DTO and status
  → Spring converts the response to JSON
```

Possible tests: a controller or MVC test checks that valid JSON reaches the correct route and returns the expected status; a service unit test checks blank-title rejection with a fake repository; a repository integration test checks the database mapping; a context test checks configuration only if custom wiring is important. Each test should protect a behavior rather than merely prove an annotation is present.

## Key takeaways

- Spring is a collection of modules and a container-based programming model, not a replacement for Java.
- The container manages beans and their dependencies based on configuration metadata.
- Keep business rules in application/domain code and web or database mechanics at their boundaries.
- Spring Framework is the foundation; Spring Boot adds conventions and application tooling.
- Use servlet MVC and reactive WebFlux for different programming models; choose based on the application's needs.
- Understand an annotation by asking what reads it, what behavior it requests, and how to verify that behavior.

## Further reading

- [Spring Framework reference: Core technologies](https://docs.spring.io/spring-framework/reference/core.html)
- [The IoC container](https://docs.spring.io/spring-framework/reference/core/beans.html)
- [Spring Web MVC](https://docs.spring.io/spring-framework/reference/web/webmvc.html)
- [Web on the reactive stack](https://docs.spring.io/spring-framework/reference/web/webflux.html)
