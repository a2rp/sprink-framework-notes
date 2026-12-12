# Chapter 29: Glossary, Troubleshooting, and Learning Path

This final chapter is a reference to revisit while building Spring applications. It collects core vocabulary, a repeatable way to investigate failures, common Spring-specific symptoms, and a practical path for continuing after the capstone.

## 1. A reliable troubleshooting method

When an application fails, resist the urge to change several annotations or settings at once. A useful investigation is small and evidence-based:

1. **Reproduce it.** Record the command, URL/method, request body, active profile, and exact action.
2. **Classify the failure.** Is it compile-time, startup, route mapping, conversion, validation, security, persistence, external network, test, or deployment?
3. **Read the first useful cause.** In a Java stack trace, inspect the deepest relevant `Caused by` section and the first application line above it.
4. **Check configuration inputs.** Confirm property names, profile, dependency versions, ports, database address, and package scanning.
5. **Make one change.** Re-run the same check and note whether the failure changed.
6. **Add a regression check.** Add or update a test that demonstrates the intended behavior.

Keep both the full error and your notes. “It broke” is less useful than “On the `test` profile, `GET /api/books/42` returns 404 even though the row exists in the local database.”

## 2. Glossary

### Java and container terms

| Term | Meaning |
|---|---|
| **JDK** | Java Development Kit: compiler and tools used to build Java applications. |
| **JVM** | Java Virtual Machine: executes Java bytecode. |
| **Dependency** | A library or component another object needs to do its work. |
| **Dependency injection (DI)** | Supplying an object with the collaborators it needs, often through its constructor. |
| **Inversion of control (IoC)** | The framework/container takes responsibility for assembling and managing selected objects. DI is a common IoC technique. |
| **Bean** | An object created or registered and managed by the Spring container. |
| **Bean definition** | Metadata describing how to create/configure a bean; it is not itself the object. |
| **ApplicationContext** | An application-oriented Spring container that manages beans and offers services such as events, messages, and resources. |
| **Component scanning** | Discovering marked classes within configured package boundaries and registering them as beans. |
| **Scope** | The lifetime/reuse rule for a bean, such as singleton or request. |
| **Profile** | A named selection of configuration or beans for an environment or use case. |
| **Proxy** | A wrapper through which calls pass so Spring can apply behavior such as transactions, caching, or async execution. |

### Web and API terms

| Term | Meaning |
|---|---|
| **Servlet container** | Runtime that accepts HTTP connections and invokes servlet components. |
| **DispatcherServlet** | Spring MVC front controller that coordinates request mapping and response handling. |
| **Controller** | Web adapter that maps request data to application operations and response behavior. |
| **DTO** | Data Transfer Object: a type designed for data entering or leaving a boundary. |
| **Message converter** | Component that converts HTTP bodies, such as JSON, to/from Java types. |
| **Validation** | Checking typed input against constraints or business rules. |
| **CORS** | Browser policy controlling whether a web origin may read a cross-origin response. It is not authentication. |
| **CSRF** | Attack that tricks a browser into sending an authenticated request using ambient credentials such as cookies. |
| **Authentication** | Establishing the identity of a user or client. |
| **Authorization** | Determining what an identity may do. |
| **Idempotency** | Property that repeating an operation has the same intended effect as performing it once. |
| **Content negotiation** | Selecting a request/response representation based on supported media types and headers. |

### Persistence, concurrency, and operations terms

| Term | Meaning |
|---|---|
| **DataSource** | Standard abstraction for obtaining database connections. |
| **JDBC** | Java API for executing SQL against relational databases. |
| **JPA** | Persistence API/specification for mapping Java entities to relational data. |
| **Hibernate** | A persistence provider that implements JPA and offers additional ORM features. |
| **Persistence context** | The set of managed entity instances whose changes a JPA provider tracks. |
| **Transaction** | A database unit of work that commits or rolls back according to its rules. |
| **Migration** | A versioned database schema change applied in a repeatable order. |
| **AOP** | Aspect-oriented programming: applying cross-cutting behavior at defined execution points. |
| **Advice** | The action an aspect runs at selected join points. |
| **Pointcut** | A rule that selects where advice applies. |
| **Backpressure** | Coordination in reactive streams where a consumer communicates how much data it can handle. |
| **Cache aside** | Read-through pattern where application code checks cache, loads source data on a miss, then stores it. |
| **Liveness** | Signal about whether a process should continue running or be restarted. |
| **Readiness** | Signal about whether an instance should receive traffic now. |
| **Correlation ID** | Identifier used to connect logs or traces related to one request/workflow. |
| **Circuit breaker** | Resilience pattern that temporarily stops calls to a failing dependency. |
| **Bulkhead** | Isolation/limit that prevents one workload from consuming all shared capacity. |

## 3. Common errors and how to investigate them

### Compilation fails

Read the first compiler error and the referenced source line. Common causes include a missing import, wrong package, incompatible Java syntax, a mismatched method signature, or a dependency absent from the build. Check the project's Java and Spring compatibility before copying an example from a different release.

### Context fails to start

Look for the bean name/type and deepest cause. Check missing or duplicate beans, constructor failures, scan roots, active profiles, required property values, and version conflicts. If the message says “expected single matching bean but found two,” resolve the ambiguity with configuration or a qualifier rather than adding more annotations randomly.

### Bean is not found

Confirm that the implementation has a component stereotype or an explicit `@Bean` definition, and that the relevant configuration class is loaded. Check package scan boundaries. An annotation on a class outside the scanned packages does not register it.

### Circular dependency

If two services require each other, examine the design. Extract a third collaborator, reverse one dependency through an interface, or use an event when one operation is an independent reaction. Lazy lookups can hide the symptom without fixing tangled responsibilities.

### MVC route returns 404

Check HTTP method, class-level and method-level path prefixes, the `DispatcherServlet` mapping, controller scanning, and path variable spelling. Confirm whether the route itself is missing or whether it matched but the requested resource does not exist; those are different conditions.

### Request returns 400

Check malformed JSON, missing fields, conversion failures, and validation rules. `"abc"` cannot become an integer; `-1` can become an integer but may fail a minimum constraint. Return a safe, field-specific message.

### Request returns 401 or 403

`401` commonly indicates missing/invalid authentication; `403` commonly indicates an authenticated user lacks permission. Inspect the security filter chain, credentials, role/authority mapping, route matcher order, method security, and resource ownership checks.

### Database connection refused

Check whether the database is running and reachable from the application's runtime, the configured host/port, profile, database name, credentials source, and driver. A hostname that works inside a container may not work from the host. Do not print credentials while diagnosing.

### Data seems missing after an update

Check whether the write participated in a transaction and committed; whether the active profile points to a different database; whether you queried the same schema; whether an exception caused rollback; and whether a cache is stale. Confirm the update count or generated key instead of assuming a method call succeeded.

### Transaction advice appears inactive

Verify that the object is managed by Spring, the call crosses the proxy, the transaction manager coordinates the same data source/entity manager, and an exception was not swallowed. Self-invocation can bypass proxy-based advice.

### Aspect, cache, or async annotation appears ignored

These features often use proxies too. Check bean registration, enabled infrastructure, pointcut/annotation placement, and whether the call came through a Spring-managed reference. Direct construction or same-object calls can bypass the proxy.

### Reactive request is slow or blocks

Find blocking JDBC/JPA calls, `.block()` calls, unbounded buffering, slow external clients, and scheduler saturation. A reactive wrapper around a blocking API is still blocking. Ensure the entire path and resource limits match the intended reactive design.

### Test fails only in the full suite

Look for static/shared mutable state, test order assumptions, database records not cleaned up, fixed ports, time dependence, or external network dependencies. Run the test alone and after the preceding test, then make setup isolated and deterministic.

## 4. A useful incident note template

When investigating a production issue, capture:

```text
Symptom and impact:
Exact time/window and affected version:
Request/job identifier:
Reproduction steps:
Evidence (status, safe logs, metrics, trace):
Likely boundary and cause:
Immediate mitigation:
Permanent fix and regression test:
Follow-up monitoring or documentation:
```

Never paste tokens, passwords, personal data, or full sensitive payloads into an issue or chat. Redact first and use authorized secure incident channels.

## Exercises with answers

### Exercise 1: categorize a failure

The project compiles, but context startup fails because two beans implement `BookRepository`. Is this an HTTP routing problem?

**Answer:** No. It is a dependency-resolution/configuration problem during context startup. Decide which bean should be used, use a qualifier or primary candidate, or load only the correct implementation.

### Exercise 2: distinguish missing route from missing data

`GET /api/books/9` maps to a controller method, but book 9 does not exist. What should you verify?

**Answer:** The mapping succeeded; now verify the service's missing-resource behavior and the API's documented response, commonly `404`. It is not necessarily a route configuration failure.

### Exercise 3: data disappeared

A service writes to one database but your SQL client shows no row. Name four checks.

**Answer:** Active profile/JDBC URL, database host and schema in the client, transaction commit/rollback, and whether the insert/update affected a row. Also check cache or a query filter.

### Exercise 4: annotation ignored

An `@Async` method is invoked with `this.method()`. Why is the call path important?

**Answer:** Self-invocation does not pass through the proxy that applies async advice, so the method may run synchronously. Move the task to another managed collaborator or redesign the boundary.

### Exercise 5: blocking in reactive flow

Does returning `Mono<Book>` make a JDBC query non-blocking?

**Answer:** No. The JDBC query remains blocking. Use a non-blocking data adapter or isolate unavoidable blocking work on bounded worker threads with a deliberate capacity plan.

### Exercise 6: do not hide the outage

Why is returning an empty list after catching every database exception dangerous?

**Answer:** It makes database failure look like a valid empty catalog, conceals an outage, and may cause users or downstream systems to make incorrect decisions.

## Final challenge: investigate a failing create request

The client posts valid-looking JSON to create a book. The application returns `500`; logs show a constraint violation after the service called the repository. Write an investigation plan and identify likely causes.

### Worked answer

First capture the exact request, status, request ID, profile, and application version. Inspect the exception cause and identify the violated database constraint without exposing raw SQL or data. Confirm whether the request's author/title values were normalized and validated, whether a duplicate/unique rule was expected, whether the schema migration matches the application model, and whether the transaction rolled back. Compare with a direct repository integration test and verify the active database/schema. If the conflict is a legitimate client condition, translate it to a stable `409` error code; if schema/configuration is wrong, fix the migration or mapping. Add a regression test for the intended duplicate/constraint behavior and an operational alert if the error represents a deployment mismatch.

## 5. What to study next

Build another small project without copying a tutorial line by line. Add one feature at a time and explain its boundary, failure modes, and tests. Useful next areas include deeper Java, relational query planning and indexes, database locking, security architecture, reactive systems, message brokers, distributed systems, cloud deployment, and performance testing.

Use official documentation for the exact versions in your project. Framework and security defaults evolve, so a blog post for a different version may be helpful background but should not override current reference guidance. Learn a tool when it solves a real problem in your project; avoid adding infrastructure only to make the architecture look advanced.

## Course completion checklist

- [ ] I can explain how a Spring context builds and manages a bean graph.
- [ ] I can choose constructor injection, scopes, and configuration boundaries intentionally.
- [ ] I can trace an MVC request from HTTP mapping to service, persistence, and response conversion.
- [ ] I can separate conversion, validation, business rules, authorization, and database constraints.
- [ ] I can reason about proxy limitations for AOP, transactions, caching, async work, and security.
- [ ] I can select a test boundary and say exactly what behavior it proves.
- [ ] I can diagnose common startup, request, data, and deployment failures using evidence.
- [ ] I can explain what must change before a learning example is production-ready.

The course is complete when you can use these ideas to build and explain a small application—not when you have memorized annotation names.

## Further reading

- [Spring Framework Reference](https://docs.spring.io/spring-framework/reference/)
- [Spring Framework testing](https://docs.spring.io/spring-framework/reference/testing.html)
- [Spring Security reference](https://docs.spring.io/spring-security/reference/)
- [Spring Boot operations and Actuator](https://docs.spring.io/spring-boot/reference/actuator/index.html)
