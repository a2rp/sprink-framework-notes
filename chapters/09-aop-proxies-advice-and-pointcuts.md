# Chapter 09: AOP, Proxies, Advice, and Pointcuts

Aspect-oriented programming (AOP) helps attach behavior to selected method executions without placing the same boilerplate inside every method. Spring AOP commonly implements this by wrapping a bean in a **proxy**. Understanding the proxy model explains both where AOP is helpful and why some calls do not trigger advice.

## 1. Cross-cutting concerns

Some behavior appears across many unrelated components: transaction boundaries, security checks, metrics, or consistent tracing. Copying the same code into dozens of methods makes it easy for one method to forget a required step. A cross-cutting mechanism can apply shared behavior at a defined boundary.

Not every repeated line needs an aspect. Logging every method can make control flow noisy; simple shared code may be a normal helper. Use AOP when the behavior is genuinely cross-cutting, has clear activation rules, and can be tested independently.

Business rules should remain visible in the service or domain model. For example, “a book may only be borrowed if it is available” is a business decision and should not be hidden inside an advice that runs based on a method name.

## 2. Proxy mental model

Suppose a caller holds a reference to a service. In a proxied design, the reference may point to a wrapper rather than directly to the target object:

```text
caller → Spring proxy → advice → target method
```

The proxy can run advice before or after the target method. Some proxies implement the target's interface; others subclass the target class. The exact proxy strategy depends on configuration and framework setup. This means a proxied object may not be identical in class to the class you wrote, and direct construction with `new` bypasses Spring's proxy entirely.

Spring AOP focuses on method-execution join points on Spring-managed beans. It is not the same as full bytecode-weaving AOP that can intercept arbitrary field access or object construction.

## 3. The main AOP vocabulary

- **Aspect:** a module containing cross-cutting behavior.
- **Join point:** a point in program execution where behavior could be applied. In Spring AOP, this is commonly a method execution.
- **Pointcut:** a rule selecting which join points an aspect applies to.
- **Advice:** the action that runs at a selected point.
- **Target:** the original object whose method is being advised.
- **Proxy:** the wrapper through which callers reach the target.
- **Weaving:** connecting the aspect to selected target behavior, performed by Spring proxy infrastructure at runtime.

Advice types include `@Before`, `@AfterReturning`, `@AfterThrowing`, `@After`, and `@Around`. Around advice is powerful because it controls whether and when the target is invoked; use it only when simpler advice types cannot express the need.

## 4. A narrow logging aspect

To use annotation-style aspects, the project needs Spring AOP support and an aspect implementation. A minimal example:

```java
@Aspect
@Component
class CatalogTimingAspect {
    @Around("execution(* example.library.catalog.CatalogService.*(..))")
    Object measure(ProceedingJoinPoint joinPoint) throws Throwable {
        long started = System.nanoTime();
        try {
            return joinPoint.proceed();
        } finally {
            long elapsed = System.nanoTime() - started;
            System.out.println(joinPoint.getSignature().getName()
                    + " took " + elapsed + " ns");
        }
    }
}
```

`@Aspect` declares the aspect. `@Component` makes it discoverable in a scanned package, or it can be registered explicitly. The `execution(...)` pointcut selects method executions under a package and class. The advice records time before and after the target call.

An around advice should normally call `proceed()` exactly once. If it never calls `proceed()`, it suppresses the target method. If it calls it twice, it runs the operation twice, which can duplicate writes or other side effects. The `finally` block records elapsed time even if the target throws. Production metrics should use a proper metrics system rather than printing on every call.

## 5. Pointcut design

Broad pointcuts such as “every method in every application package” can affect startup, performance, and behavior in surprising ways. Prefer a narrow package, annotation, or named pointcut that communicates the intended boundary.

```java
@Pointcut("execution(* example.library.catalog..*(..))")
void catalogOperations() {}

@Before("catalogOperations()")
void beforeCatalogOperation(JoinPoint joinPoint) {
    // Small, safe diagnostic action.
}
```

A named pointcut helps reuse the selection rule. Keep expressions readable and review them when packages or public APIs change. The pointcut is part of the application's behavior, not merely decoration.

## 6. Advice types and failure behavior

Use the narrowest advice type that matches the intent:

```java
@Before("execution(* example.library.catalog.CatalogService.find*(..))")
void beforeFind() { /* record safe diagnostic information */ }

@AfterReturning(pointcut = "execution(* example.library.catalog.CatalogService.find*(..))",
                returning = "result")
void afterFind(Object result) { /* observe a successful result */ }

@AfterThrowing(pointcut = "execution(* example.library.catalog.CatalogService.*(..))",
              throwing = "failure")
void afterFailure(Throwable failure) { /* report a failure safely */ }
```

Do not swallow exceptions in monitoring advice. If instrumentation fails, decide whether it should affect the business operation; most diagnostic code should avoid replacing the application's original result or exception. Never log passwords, tokens, or full request bodies indiscriminately.

## 7. Self-invocation: a common surprise

Imagine one method on a proxied bean calls another method using `this`:

```java
@Service
class CatalogService {
    public void importCatalog() {
        this.saveOne();
    }

    @Transactional
    public void saveOne() {
        // save data
    }
}
```

The internal call goes directly from the target object to itself; it does not pass through the external proxy. Proxy-based advice such as transaction advice may therefore not run for that self-invocation. A typical fix is to move the advised operation to another Spring bean with a clear responsibility, then call that bean through its injected proxy. Avoid injecting a bean into itself just to route around the proxy; redesign the boundary first.

Other proxy limitations can depend on proxy type, method visibility, final classes/methods, and framework configuration. When advice appears not to run, verify that the object came from Spring, the pointcut matches, proxy support is enabled, and the call crosses the proxy boundary.

## 8. AOP and transactions

Declarative transaction management commonly uses proxy-based AOP. An annotation can mark a method as a transaction boundary; an interceptor starts, commits, or rolls back work around the call. This is convenient, but the proxy rules still matter. A transaction annotation on a method called only by another method of the same target can be bypassed by self-invocation.

Transaction semantics, rollback behavior, and data consistency are important enough for a separate chapter. Do not assume that the presence of an annotation alone proves a transaction is active. Test behavior through the Spring-managed boundary and use a real or appropriately configured test database when verifying persistence.

## 9. Testing an aspect

Test the actual behavior you care about. For a timing aspect, you might verify that the target method result is preserved and that advice runs. For transaction advice, an integration test can verify commit or rollback behavior. Avoid testing private helper methods of an aspect; assert externally visible behavior at the proxied bean boundary.

If the test constructs the target using `new`, the Spring proxy does not exist. Load the relevant context or use the supported test setup that enables AOP. Also include a negative case where the pointcut should not match, so the aspect is not accidentally applied too broadly.

## Exercises with answers

### Exercise 1: identify proxy parts

In `caller → proxy → advice → target`, which object contains the original business method implementation?

**Answer:** The target object contains the original method implementation. The proxy wraps access to it and allows advice to run around the call.

### Exercise 2: around advice

Why can calling `proceed()` twice be dangerous for an advised method that writes a database record?

**Answer:** It invokes the target twice, so the method may create duplicate records or repeat another side effect.

### Exercise 3: self-invocation

Why might an advised method not run its transaction advice when called through `this.method()` from another method on the same bean?

**Answer:** The internal call does not cross the Spring proxy; it goes directly to the target. Proxy-based advice is applied when the call passes through the proxy.

### Exercise 4: choose advice type

You need to record a diagnostic marker before a method and do not need to change its return value. Which is simpler: `@Before` or `@Around`?

**Answer:** `@Before` is simpler and expresses the intent directly. Around advice is more powerful than needed.

### Exercise 5: failure-safe diagnostics

An aspect catches every exception and returns `null` so the app “keeps running.” What design problem does this create?

**Answer:** It hides failure from callers and can turn an error into invalid data or apparent success. Diagnostic advice should preserve the target's result or failure unless a deliberate application policy says otherwise.

## Challenge: time only catalog reads

Write an aspect that measures only `findById` methods on a catalog service. Confirm that a matching call preserves its return value and that a write method is not advised. Identify one safe way to report the measurement.

### Worked solution sketch

Use a pointcut restricted to the catalog package and a `findById` method pattern. In an around advice, record the start time, call `proceed()` once inside `try`, and publish elapsed time in `finally`. Preserve and return the target result. A production-safe report would be a metric with bounded labels, not a log label containing arbitrary IDs or user-supplied text. Test through a Spring-managed service proxy and include a write operation to verify it is excluded.

## Key takeaways

- Spring AOP applies behavior through proxies around Spring-managed beans.
- A pointcut selects method executions; advice defines the added behavior.
- Keep aspects narrow and use the least powerful advice type that works.
- Around advice must preserve results, propagate failures, and normally proceed once.
- Self-invocation bypasses proxy-based advice because the call does not cross the proxy.
- Keep business policy in visible application methods and test advised behavior through the proxy boundary.

## Further reading

- [Spring AOP concepts](https://docs.spring.io/spring-framework/reference/core/aop/introduction-defn.html)
- [Spring AOP pointcuts](https://docs.spring.io/spring-framework/reference/core/aop/pointcuts.html)
- [Spring AOP advice](https://docs.spring.io/spring-framework/reference/core/aop/ataspectj/advice.html)
