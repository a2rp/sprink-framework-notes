# Chapter 03: Beans, Configuration, and Lifecycle

Spring can manage objects only after it has been told which objects belong to the application and how to create them. Those instructions are **configuration metadata**. This chapter explains bean definitions, Java and XML configuration, factory methods, and the basic create-use-close lifecycle.

## 1. A bean definition describes how to create an object

A bean definition is not the object itself. It is a recipe containing information such as the class or factory method, constructor arguments, property values, dependencies, scope, and lifecycle callbacks. Spring reads definitions and uses them to create objects, usually when the context starts for singleton beans.

For a simple bean, configuration can declare a factory method:

```java
@Configuration
class CatalogConfiguration {
    @Bean
    BookRepository bookRepository() {
        return new InMemoryBookRepository();
    }
}
```

The method's return type communicates what the bean provides. The method name commonly becomes the bean name, here `bookRepository`. The implementation is created by the method. This style is useful for third-party classes, implementation selection, and objects that need custom construction.

## 2. `@Configuration` and `@Bean`

`@Configuration` marks a class as a source of bean definitions. A method annotated with `@Bean` returns an object to register in the context.

```java
@Configuration
class ApplicationConfiguration {
    @Bean
    Clock applicationClock() {
        return Clock.systemUTC();
    }

    @Bean
    CatalogService catalogService(BookRepository repository, Clock clock) {
        return new CatalogService(repository, clock);
    }
}
```

Spring resolves method parameters from other beans. This makes relationships visible and avoids manually looking up dependencies in the application context. The dependency types and imports are ordinary Java types plus Spring annotations.

Prefer asking Spring for collaborator parameters rather than calling one factory method from another. This is clear and keeps construction relationships explicit:

```java
@Bean
CatalogService catalogService(BookRepository repository, Clock clock) {
    return new CatalogService(repository, clock);
}
```

Do not assume that every direct Java method call between `@Bean` methods behaves like a container lookup in every configuration style. Parameters make the intended dependency unambiguous and work well across configuration arrangements.

## 3. Bean names and type-based resolution

By default, a `@Bean` method's name is a bean name. An explicit name can be provided when an integration needs a stable identifier:

```java
@Bean("primaryBookRepository")
BookRepository bookRepository() {
    return new InMemoryBookRepository();
}
```

Application code should usually depend on the type or interface, not the string name. String-based lookup is more fragile because renaming a bean name can break callers without a compiler error. When multiple beans have the same type, resolve that ambiguity intentionally using configuration, qualifiers, or a primary candidate; Chapter 04 covers those cases.

## 4. XML configuration in existing applications

XML is another way to declare bean definitions. You may see it in older projects or systems that need externally editable wiring.

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
       https://www.springframework.org/schema/beans/spring-beans.xsd">
    <bean id="bookRepository" class="example.InMemoryBookRepository"/>
    <bean id="catalogService" class="example.CatalogService">
        <constructor-arg ref="bookRepository"/>
    </bean>
</beans>
```

This tells Spring to construct the repository, then pass it to the service constructor. Java configuration expresses the same idea in code. Neither format makes a bad object design good; both are ways to describe assembly. In a new project, choose one approach consistently unless there is a clear reason to combine them.

## 5. Factory methods and third-party objects

Sometimes the object is not one of your classes or needs special construction. A `@Bean` method acts as a factory:

```java
@Bean
DateTimeFormatter dateFormatter() {
    return DateTimeFormatter.ISO_LOCAL_DATE;
}
```

You can also define a bean using a factory class's instance method when required by the library. Keep factory code focused: it should construct and configure the object, not perform unrelated application workflows.

Be careful with objects whose lifecycle Spring does not fully control. If a third-party library starts threads or opens resources during construction, know how it should be stopped, and register an appropriate destroy callback where the container manages that object.

## 6. Lifecycle: create, initialize, use, destroy

A managed object's lifecycle can be pictured as:

```text
definition registered
  → object constructed
  → dependencies supplied
  → initialization callback
  → object used by application
  → context shutdown
  → destruction callback
```

For resource-owning beans, explicit initialization and cleanup methods can be registered:

```java
@Bean(initMethod = "start", destroyMethod = "stop")
CatalogCache catalogCache(BookRepository repository) {
    return new CatalogCache(repository);
}
```

The `start` method should run only after dependencies are ready; `stop` should release owned resources such as a background worker. The context must be closed for destruction callbacks to run. A try-with-resources block is convenient for a standalone context. A web application or container usually owns the context lifecycle for you.

Avoid doing large amounts of work in constructors. Constructors should establish valid state from inputs. Long network calls in constructors make object creation difficult to reason about and can cause application startup to hang. If startup work is necessary, give it a clear timeout and failure policy.

## 7. Lifecycle callback example

```java
final class CatalogCache {
    private final BookRepository repository;
    private boolean running;

    CatalogCache(BookRepository repository) {
        this.repository = repository;
    }

    public void start() {
        int initialCount = repository.count();
        System.out.println("Preparing cache for " + initialCount + " books");
        running = true;
    }

    public void stop() {
        if (running) {
            System.out.println("Stopping catalog cache");
            running = false;
        }
    }
}
```

This example is only illustrative: a real cache may need thread safety, error handling, and bounded work. The important point is the ownership rule. If `CatalogCache` creates a resource, it should normally know how to release it. The context coordinates the callback but does not remove that responsibility.

## 8. Immutable configuration values

Bean configuration should make dependencies explicit. For values that vary by environment, avoid scattering literal hostnames or credentials across factory methods. Later, the Environment and profiles chapters explain how to externalize settings. Never place real secrets in committed configuration files.

Use clear method names and narrow return types. A method called `bookRepository` returning a `BookRepository` is easier to understand than a generic method called `build` returning `Object`.

## 9. Common configuration errors

- **Duplicate bean definitions:** two configuration paths register the same name unexpectedly. Search configuration imports and component scanning.
- **Missing dependency:** a factory method requests a type with no registered bean. Register the implementation or fix scanning/configuration.
- **Multiple candidates:** more than one bean matches a required type. Select one deliberately rather than hiding the ambiguity.
- **Wrong package scanned:** component scanning starts too high or too low in the package tree. Verify the base package and class location.
- **Resource never closed:** a manually created context or resource-owning bean is not shut down. Ensure the context lifecycle reaches its close callback.
- **Startup logic in a constructor:** an external failure blocks object creation and gives little control over retries or timeouts. Move the work to an explicit lifecycle or application operation.

When a context fails to start, do not begin by adding annotations at random. Find the bean name or type Spring could not create, inspect its constructor/factory method, and follow the dependency chain to the first missing or failing collaborator.

## Exercises with answers

### Exercise 1: definition versus object

What is the difference between a bean definition and a bean instance?

**Answer:** A bean definition is metadata describing how Spring should create and manage an object. A bean instance is the actual object created from that metadata.

### Exercise 2: configuration method

Why might a `@Bean` method be a good way to register a class from a third-party library?

**Answer:** You cannot add Spring annotations to a class you do not own, but your configuration can construct it and return it as a managed bean.

### Exercise 3: naming

What name will commonly be used for a bean declared by a method named `searchClient()` with `@Bean` and no explicit name?

**Answer:** `searchClient`, the factory method name, is the default bean name.

### Exercise 4: cleanup

A bean owns a scheduled executor it created. What lifecycle concern must the application handle?

**Answer:** The executor must be shut down when the application context closes. Register a destruction callback or otherwise ensure the owning component closes it, using appropriate graceful termination behavior.

### Exercise 5: choose format

You are adding one new configuration class to a plain Java application. What is a reasonable default format and why?

**Answer:** Java configuration is a reasonable default because bean creation is visible in typed Java methods and can be refactored by the compiler-aware tooling. XML can still be appropriate for an existing XML-based system or a specific operational requirement.

## Challenge: configure a resource-owning bean

Create a class called `ReportWorker` with a constructor receiving a `ReportRepository`, a `start()` method that marks the worker active, and a `stop()` method that releases its resource. Register it with `@Bean(initMethod = "start", destroyMethod = "stop")`. Open the context, retrieve the worker, perform one simple method call, then close the context and verify that cleanup runs.

### Worked solution sketch

```java
@Configuration
class ReportConfiguration {
    @Bean
    ReportRepository reportRepository() {
        return new InMemoryReportRepository();
    }

    @Bean(initMethod = "start", destroyMethod = "stop")
    ReportWorker reportWorker(ReportRepository repository) {
        return new ReportWorker(repository);
    }
}
```

Use an `AnnotationConfigApplicationContext` in a try-with-resources statement. Retrieve `ReportWorker.class`, call a read-only demonstration method, and let the block close. `start()` should run once after dependency injection; `stop()` should run as the context shuts down. A robust test can use a fake worker or observable counter instead of relying only on printed output.

## Key takeaways

- Configuration metadata describes beans; factory methods produce their instances.
- `@Configuration` and `@Bean` are useful for explicit, typed object assembly.
- Constructor arguments and bean method parameters show required dependencies clearly.
- XML and Java configuration are alternative ways to describe object graphs.
- Lifecycle callbacks are for real initialization and cleanup responsibilities, not hidden business workflows.
- Close contexts that your code creates, and ensure managed resources have a cleanup plan.

## Further reading

- [Spring bean definitions](https://docs.spring.io/spring-framework/reference/core/beans/definition.html)
- [Java-based configuration](https://docs.spring.io/spring-framework/reference/core/beans/java.html)
- [Bean lifecycle and customization](https://docs.spring.io/spring-framework/reference/core/beans/factory-nature.html)
