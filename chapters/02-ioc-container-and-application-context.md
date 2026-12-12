# Chapter 02: The IoC Container and Application Context

The Spring container is the part of Spring that creates, configures, connects, and manages selected application objects. Learning the container is the foundation for understanding every later annotation and integration. This chapter builds a small context from Java configuration and explains how to inspect it without turning the container into a service locator.

## 1. What “inversion of control” means

In a small Java program, you often create objects directly:

```java
BookRepository repository = new InMemoryBookRepository();
CatalogService service = new CatalogService(repository);
```

The code that writes these lines controls construction. With Spring, configuration tells the container which objects to construct and what they depend on. The container performs the wiring and manages their lifecycle. The application still calls `service.bookCount()`; Spring is not a replacement for method calls or ordinary object-oriented design.

The control being inverted is **who assembles the object graph**. The class declares its required collaborators, while the container supplies them. This makes construction decisions easier to change outside business classes.

## 2. Bean definitions and bean instances

A **bean definition** is metadata describing an object the container should manage: its type, how it is constructed, its dependencies, its scope, and optional lifecycle behavior. A **bean instance** is the actual Java object created from that metadata. The terms are related, but not identical.

An `ApplicationContext` can load bean definitions from Java configuration classes, component scanning, XML, or combinations supported by the application. Modern examples often use Java configuration and annotations, but XML remains relevant when maintaining older applications.

## 3. Create a context with Java configuration

Assume `spring-context` and its compatible dependencies are on the classpath. The exact dependency version belongs in the project's dependency-management configuration.

```java
import org.springframework.context.annotation.AnnotationConfigApplicationContext;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

interface MessageSource {
    String message();
}

final class HelloMessageSource implements MessageSource {
    @Override
    public String message() {
        return "Hello from a Spring-managed object";
    }
}

@Configuration
class AppConfig {
    @Bean
    MessageSource messageSource() {
        return new HelloMessageSource();
    }
}

public class Main {
    public static void main(String[] args) {
        try (var context = new AnnotationConfigApplicationContext(AppConfig.class)) {
            MessageSource source = context.getBean(MessageSource.class);
            System.out.println(source.message());
        }
    }
}
```

The `AnnotationConfigApplicationContext` reads the configuration class, creates the bean, and keeps it available. `getBean(MessageSource.class)` asks for an object by type. The `try` block closes the context when done; that matters when managed beans own resources or register callbacks. A context can also be created and then refreshed explicitly, but the constructor above performs the normal setup for this simple case.

`@Bean` appears on a method because the method describes how to produce the object. It can be useful when constructing a third-party class you cannot annotate or when configuration should choose one implementation. Later chapters compare it with component scanning.

## 4. Why an application context instead of `new` everywhere?

Direct construction remains useful in tests, small programs, and places where a dependency graph is simple. Spring is valuable when an application has many components and infrastructure concerns that need consistent setup.

Consider a service with a repository dependency. A container can:

- create the repository implementation;
- supply it to the service constructor;
- create other objects that depend on the service;
- apply container-managed behavior such as proxy-based transactions where configured;
- provide lifecycle coordination and application-wide services.

But asking `context.getBean(...)` everywhere makes classes depend on a global lookup mechanism. Prefer constructor injection: the dependencies stay visible and the class can be tested without starting Spring.

## 5. BeanFactory and ApplicationContext

`BeanFactory` is the basic container contract for managing beans. `ApplicationContext` builds on that foundation and adds common application features such as event publication, message resolution for internationalization, and resource loading. For ordinary application setup, `ApplicationContext` is the interface you will encounter most often.

You rarely need to choose between them manually in a modern application. It is still useful to know why framework documentation distinguishes the interfaces: the basic container and the application-oriented context provide related but different capabilities.

## 6. Getting beans: prefer injection over lookup

For a one-time demonstration, `context.getBean` makes the container visible. In application code, define dependencies in constructors and let Spring call those constructors when creating beans:

```java
@Configuration
class CatalogConfig {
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

The method parameter expresses the dependency. The container resolves it by type. If no matching bean exists, context creation fails with a useful wiring error instead of letting the application silently start in a broken state.

Avoid this style in ordinary services:

```java
final class CatalogService {
    private final ApplicationContext context;

    CatalogService(ApplicationContext context) {
        this.context = context;
    }

    BookRepository repository() {
        return context.getBean(BookRepository.class);
    }
}
```

This hides the service's actual dependency and couples it to Spring. A constructor receiving `BookRepository` is clearer. Container lookup can be justified for genuinely dynamic plugin or factory scenarios, but it should not be the default.

## 7. Startup, refresh, and shutdown at a high level

During context startup, Spring reads configuration metadata, registers bean definitions, creates many singleton beans, resolves their dependencies, and runs supported initialization callbacks. The context then becomes available for application work. On shutdown, Spring can invoke destruction callbacks for managed objects that need cleanup.

You normally should not put expensive external work in constructors. Constructors should establish valid object state. Use explicit initialization mechanisms when a bean must perform startup work, and ensure the work has clear failure behavior and an appropriate shutdown counterpart.

A container startup error is often a configuration problem: a required bean is missing, multiple candidates match, a constructor failed, or a dependency cannot initialize. Read the deepest meaningful cause in the exception chain, then find the first application configuration line associated with it.

## 8. Singleton is a scope, not a global static object

The default Spring bean scope is usually singleton **per bean definition per container**. That means the context normally reuses one managed instance when the bean is requested. It does not mean the object is a Java `static` field shared by every process, every container, or every server.

A singleton service should usually be stateless with respect to per-request user data. If a shared service stores the current user's name in a mutable instance field, two concurrent requests can overwrite each other's data. Put request-specific data in method parameters or an appropriate request-scoped component instead. Bean scopes are covered in detail later.

## 9. A context test

A small test can verify both that the context starts and that it contains the expected bean:

```java
@Test
void configurationCreatesMessageSource() {
    try (var context = new AnnotationConfigApplicationContext(AppConfig.class)) {
        MessageSource source = context.getBean(MessageSource.class);
        assertEquals("Hello from a Spring-managed object", source.message());
    }
}
```

This is an integration-style test of configuration and bean creation. If you only want to test `HelloMessageSource.message()`, instantiate it directly instead; loading a context would add no value.

## Exercises with answers

### Exercise 1: identify the control

In direct Java construction, who chooses the `CatalogService` repository implementation? In the configuration example, who supplies it?

**Answer:** With direct construction, the code that calls the constructor chooses the implementation. With Spring configuration, the container resolves the `BookRepository` bean and supplies it to the service factory method or constructor.

### Exercise 2: missing bean

Your configuration asks Spring to create `CatalogService(BookRepository repository)`, but no `BookRepository` bean is registered. What should you investigate?

**Answer:** Check whether a bean definition exists, whether the configuration class is loaded, whether component scanning covers the implementation package, and whether the intended implementation is conditionally disabled. The container cannot inject a dependency that it does not know about.

### Exercise 3: service locator or injection?

Why is `context.getBean(BookRepository.class)` inside a service usually less clear than constructor injection?

**Answer:** It hides the dependency from the constructor and couples the service to the container API. Constructor injection makes required collaborators explicit and lets a unit test construct the service with a fake repository.

### Exercise 4: singleton meaning

Does Spring's singleton scope guarantee one instance across every JVM process running your application?

**Answer:** No. It means one managed instance for that bean definition in that particular container. Separate processes or contexts can each have their own instance.

### Exercise 5: choose the test boundary

You want to test a service rule that rejects an empty title. Do you need `ApplicationContext`?

**Answer:** No. A unit test can instantiate the service directly with a fake repository. Use a context test when you need confidence in Spring wiring or container behavior.

## Challenge: create a two-bean context

Create a `GreetingFormatter` interface, an implementation that formats a name, and a `GreetingService` that receives the formatter through its constructor. Register both with `@Bean` methods. Start an `AnnotationConfigApplicationContext`, retrieve only the service, and verify the formatted greeting.

### Worked solution

```java
interface GreetingFormatter {
    String format(String name);
}

final class SimpleGreetingFormatter implements GreetingFormatter {
    @Override
    public String format(String name) {
        return "Hello, " + name + "!";
    }
}

final class GreetingService {
    private final GreetingFormatter formatter;

    GreetingService(GreetingFormatter formatter) {
        this.formatter = formatter;
    }

    String greet(String name) {
        return formatter.format(name);
    }
}

@Configuration
class GreetingConfig {
    @Bean
    GreetingFormatter greetingFormatter() {
        return new SimpleGreetingFormatter();
    }

    @Bean
    GreetingService greetingService(GreetingFormatter formatter) {
        return new GreetingService(formatter);
    }
}
```

Then use a try-with-resources context and retrieve `GreetingService.class`. Calling `greet("Mina")` should return `Hello, Mina!`. Retrieving only the top-level service demonstrates that Spring builds the dependency graph behind it.

## Key takeaways

- The container assembles an object graph from bean definitions.
- `ApplicationContext` is the common application-oriented container API.
- Use constructor injection for normal application dependencies; reserve direct bean lookup for special dynamic cases.
- A Spring singleton is scoped to a bean definition and a container, not a global static object.
- Context tests check configuration; direct unit tests are simpler for ordinary Java behavior.

## Further reading

- [Spring IoC container overview](https://docs.spring.io/spring-framework/reference/core/beans.html)
- [ApplicationContext and container basics](https://docs.spring.io/spring-framework/reference/core/beans/basics.html)
- [Java-based container configuration](https://docs.spring.io/spring-framework/reference/core/beans/java.html)
