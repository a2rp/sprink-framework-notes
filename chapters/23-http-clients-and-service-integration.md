# Chapter 23: HTTP Clients and Service Integration

Spring applications often call other HTTP services. A remote call can be slow, unavailable, malformed, or rate-limited. A good integration hides transport details behind a small client boundary, sets timeouts, translates expected responses, and retries only when doing so is safe.

## 1. Choose the right Spring client

Spring Framework provides several client styles. Check the documentation for your project's exact version because the preferred API changes over time.

- **`RestClient`** is a synchronous client with a fluent API. It fits ordinary imperative applications.
- **`WebClient`** is a non-blocking reactive client. It fits reactive or streaming workflows when the dependency path is designed for non-blocking I/O.
- **HTTP Service Clients** let you declare an HTTP service as a Java interface and create a proxy backed by a client adapter.
- **`RestTemplate`** is the older synchronous template API. In Spring Framework 7.0 it is deprecated in favor of `RestClient`; older projects may still use it and can migrate gradually.

Do not mix clients without a reason. Use one clear abstraction per integration and keep the rest of your application independent of client-library details.

## 2. A simple `RestClient` request

```java
@Component
class CatalogApiClient {
    private final RestClient restClient;

    CatalogApiClient(RestClient.Builder builder) {
        this.restClient = builder
                .baseUrl("https://catalog.example.test")
                .defaultHeader("Accept", "application/json")
                .build();
    }

    BookResponse findBook(long id) {
        return restClient.get()
                .uri("/api/books/{id}", id)
                .retrieve()
                .body(BookResponse.class);
    }
}
```

This shows the shape of a synchronous call. A real project must configure the builder or request factory to meet its timeout, TLS, connection-pool, proxy, and observability requirements. The exact bean availability depends on whether the project uses plain Spring Framework or Spring Boot; plain Framework configuration may need to provide the builder explicitly.

Use URI templates and variables rather than concatenating user input into a URL. Validate the identifier and encode query values correctly. Do not accept an arbitrary complete URL from a caller and fetch it without SSRF protections; attackers may try to reach internal addresses or metadata services.

## 3. Declare a typed HTTP interface

For a larger API client, an annotated interface can make the contract visible:

```java
@HttpExchange("/api/books")
interface CatalogHttpService {
    @GetExchange("/{id}")
    BookResponse find(@PathVariable long id);

    @PostExchange
    BookResponse create(@RequestBody CreateBookRequest request);
}
```

A supported adapter such as `RestClientAdapter` can back a generated proxy through `HttpServiceProxyFactory`. The interface gives calling code a typed method; it does not make the remote network reliable. Version availability and return types depend on the chosen adapter and Framework version, so use the matching official reference.

## 4. Timeouts are essential

A network call without a finite timeout can tie up threads for too long. Configure a connect timeout and a response/read timeout using the selected HTTP request factory/client. These are different failure points:

- connect timeout: establishing the connection took too long;
- response timeout: the remote service did not return data in time;
- pool-acquisition timeout: no local connection was available from the client pool.

Choose timeouts based on the caller's total latency budget and the remote service's expected behavior. A 30-second timeout is not harmless if the web request itself has a 2-second deadline. Propagate an overall deadline where possible and avoid retrying past the caller's useful time window.

## 5. Translate remote responses at the boundary

Remote status codes should be interpreted by the client adapter or application service, not leaked through every layer. A remote `404` might mean “not found” in your own API, “optional data absent,” or an integration defect, depending on the contract.

```java
try {
    return remoteClient.findBook(id);
} catch (RestClientResponseException failure) {
    if (failure.getStatusCode().value() == 404) {
        throw new RemoteBookUnavailableException(id);
    }
    throw new CatalogProviderException("Catalog request failed", failure);
}
```

The exact exception classes differ across clients. Keep the translation in a narrow integration adapter. Do not return a fabricated successful object when the provider failed unless the domain explicitly defines a safe fallback.

## 6. Retry safely

Retries can help with transient failures, but they can multiply load and duplicate side effects. A retry policy should specify:

- which errors are transient and eligible;
- a small maximum attempt count;
- exponential backoff and jitter;
- a total time budget;
- whether the operation is idempotent or protected by an idempotency key;
- how retry exhaustion is reported and monitored.

Retrying a GET may be safe if the provider contract is read-only, but still has cost. Retrying a POST after a timeout can duplicate a write because the server may have committed before the connection failed. Do not retry every exception or every 5xx automatically.

## 7. Circuit breakers and bulkheads

A circuit breaker can temporarily stop calls to a failing dependency so the application does not waste resources on requests likely to fail. A bulkhead limits how much capacity one integration can consume. These patterns are commonly provided by resilience libraries rather than the Spring Framework core.

Use them with observable thresholds and recovery behavior. A circuit breaker does not repair the remote service; it protects local capacity while the application reports a controlled failure or uses a valid fallback. A fallback should preserve correct business meaning, not silently invent success.

## 8. Authentication, TLS, and secret handling

Use TLS for sensitive traffic. Store API credentials in a secret manager or environment-provided secret mechanism, not source code. Avoid logging authorization headers, tokens, or full sensitive request/response bodies. Rotate credentials and set the least privilege needed by the integration.

Validate remote certificate behavior rather than disabling certificate verification. If the remote service uses a token, add it through a controlled interceptor or request customization with safe redaction. Do not forward an incoming user's credential to another service unless the trust and delegation design explicitly requires it.

## 9. Observability and correlation

Record dependency name, duration, outcome category, and retry count. Use metrics with bounded labels; do not put user IDs or arbitrary URLs into metric labels because this can create unbounded cardinality. Propagate a correlation/trace context through supported instrumentation so one user operation can be followed across services.

Distinguish “remote returned a business not-found” from “connection refused” and “timed out.” Operators need that classification to diagnose whether a defect is local, remote, or network-related.

## 10. Test an HTTP integration

Unit-test the service with a fake client interface. Separately test the HTTP client adapter against a mock HTTP server or controlled test server to verify URI construction, headers, serialization, error mapping, and timeout behavior. Avoid making normal unit tests depend on a public internet service.

Test at least one success, one remote client error, one server failure, malformed response data, and timeout/retry policy where those outcomes matter. Keep credentials fake and harmless.

## Exercises with answers

### Exercise 1: choose a client

An imperative Spring MVC service needs a normal synchronous GET and the project uses a recent Framework version. Which API is a current synchronous fluent option?

**Answer:** `RestClient` is the synchronous fluent client. Confirm the selected Framework version supports it; older projects may use `RestTemplate`.

### Exercise 2: WebClient wrapper

Does wrapping a blocking `RestTemplate` call in `Mono.fromCallable` make the network I/O non-blocking?

**Answer:** No. The call is still blocking, though it can be isolated on a bounded worker scheduler. Use a non-blocking client and compatible downstream path for non-blocking I/O.

### Exercise 3: retry a POST

A POST times out with no response. Why is an automatic retry potentially unsafe?

**Answer:** The remote service may have committed the operation before the timeout. Retrying can create a duplicate unless idempotency/deduplication protects the operation.

### Exercise 4: timeout budget

Why should a remote service timeout be shorter than or aligned with the caller's overall deadline?

**Answer:** If the dependency waits longer than the caller can wait, threads and resources are tied up after the result is no longer useful. Retries can also exceed the caller's latency budget.

### Exercise 5: test boundary

Which test should verify that a path variable is encoded into the expected outgoing URL: service unit test with a fake, or client-adapter test with a mock server?

**Answer:** The client-adapter test with a mock server verifies actual request construction. A service unit test with a fake checks business behavior independently of HTTP details.

## Challenge: build a resilient catalog adapter

Design an adapter for a remote catalog that performs a GET by ID. Include URI-safe parameter handling, timeouts, error translation, a bounded retry policy, secret-safe logs, and tests.

### Worked solution sketch

Create a `CatalogProvider` interface and a Spring-managed implementation backed by `RestClient`. Configure a finite connect/response timeout in the underlying request factory and use a URI template for the ID. Translate 404 into a domain-specific absence result; translate connection and server failures into a provider exception. Retry only a narrow set of transient GET failures a small number of times with exponential backoff and jitter, bounded by the caller's deadline. Log dependency name, duration, result category, and trace ID, while redacting credentials and response bodies. Unit-test service behavior with a fake provider, and use a mock server to test URI, headers, response mapping, 404 handling, and retry count.

## Key takeaways

- Match client style to the application: `RestClient` for synchronous fluent calls, `WebClient` for reactive/non-blocking flows, or HTTP service interfaces for typed contracts.
- Add finite connection and response timeouts and respect the caller's deadline.
- Translate remote failures inside a narrow adapter boundary.
- Retry only known transient errors and only when duplicate effects are safe.
- Protect credentials, use TLS, and limit log/metric data.
- Test the HTTP adapter locally with a controlled server, not a public dependency.

## Further reading

- [Spring REST clients](https://docs.spring.io/spring-framework/reference/integration/rest-clients.html)
- [RestClient](https://docs.spring.io/spring-framework/reference/integration/rest-clients.html#rest-restclient)
- [HTTP Service Clients](https://docs.spring.io/spring-framework/reference/integration/rest-clients.html#rest-http-interface)
- [WebClient](https://docs.spring.io/spring-framework/reference/web/webflux-webclient.html)
