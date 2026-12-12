# Chapter 27: Configuration, Logging, and Production Readiness

An application that works on a laptop is not automatically ready to run for users. Production readiness includes safe configuration, useful diagnostics, health signals, resource limits, security, and a deployment process that can be repeated. Spring Framework provides integration points; the application and its hosting platform still own many operational choices.

## 1. Externalize environment-specific settings

Keep environment-specific values outside source code: service URLs, database locations, timeouts, feature settings, and file limits. Provide values through the deployment environment, configuration service, or secret manager. Validate required settings during startup so the application fails clearly before it serves requests.

Separate harmless defaults from dangerous defaults. A local development port may have a safe default. A production password, signing key, or allowed-origin policy should not silently default to a weak or overly broad value.

Use distinct configuration for local, test, and production behavior without committing real secrets. Document required keys and their expected format. Log that configuration loaded, but never print the secret values.

## 2. Use a logging facade

Use a logging API such as SLF4J and a configured logging implementation rather than `System.out.println` in application code:

```java
private static final Logger log = LoggerFactory.getLogger(CatalogService.class);

void refresh(long catalogId) {
    log.info("Refreshing catalog {}", catalogId);
    try {
        // work
    } catch (CatalogProviderException failure) {
        log.warn("Catalog refresh failed for {}", catalogId, failure);
        throw failure;
    }
}
```

Parameterized logging avoids unnecessary string formatting when a log level is disabled. Include useful context such as an operation ID, but do not include passwords, access tokens, payment data, or entire untrusted request bodies.

## 3. Choose log levels intentionally

- **ERROR:** an operation failed and needs attention or a clear incident record.
- **WARN:** unexpected or degraded behavior that may need investigation.
- **INFO:** important lifecycle or business-operational events.
- **DEBUG:** detailed diagnostic context suitable for controlled troubleshooting.
- **TRACE:** very detailed information, usually disabled in production.

Do not log the same exception at every layer. Choose one boundary to record the stack trace, then add context as the error propagates. Duplicate logs make it harder to see one event among many and inflate storage costs.

## 4. Structured logs and correlation IDs

Structured logs store fields such as timestamp, severity, service, environment, operation, and correlation ID so systems can filter and aggregate events. Use a request/correlation ID to connect related logs across a request path. Avoid using arbitrary user input as a log field without sanitization; control characters can forge log lines.

Thread-local logging context such as MDC can help attach a correlation ID, but async work runs on another thread. Propagate context explicitly or use supported task decorators. Do not assume context automatically crosses thread boundaries.

## 5. Logs, metrics, traces, and health

These signals answer different questions:

- **Logs:** what happened in a specific event?
- **Metrics:** how often and how long does a behavior occur?
- **Traces:** which services and operations contributed latency to one request?
- **Health checks:** is the process or a dependency able to perform its role?

Spring Framework can integrate with observability libraries, but a health endpoint such as Spring Boot Actuator is a Boot feature/additional component, not automatic functionality in every plain Framework application. Decide which library or platform provides each signal and expose operational endpoints with access control.

Health checks should be meaningful. A liveness check asks whether the process should be restarted. A readiness check asks whether the instance should receive traffic. If every dependency outage makes every instance fail liveness, an orchestrator can restart healthy processes repeatedly and worsen an outage.

## 6. Secrets and logs

Treat logs as durable data that may be copied to external systems. Redact credentials and sensitive fields before logging. Do not log authorization headers, session IDs, password inputs, signing keys, or private request contents. Set access and retention policies for logs and protect them like other sensitive operational data.

If a secret appears in logs or source control, assume it is exposed. Rotate it, remove unsafe copies where possible, and investigate access rather than relying only on deletion.

## 7. Startup and shutdown

Production startup should validate critical configuration, connect to required dependencies or report that readiness is unavailable, and avoid serving traffic before the application is ready. Define what happens when an optional dependency is down versus a required one.

Graceful shutdown should stop accepting new work, allow active requests/jobs to finish within a time budget, and close owned resources. A shutdown timeout that is shorter than a normal transaction may interrupt work; one that is unbounded may block deployments forever.

## 8. Resource and security defaults

Review finite limits for:

- HTTP request and response sizes;
- upload sizes and accepted file formats;
- connection and response timeouts;
- database pool size and acquisition timeout;
- async executor threads and queue capacity;
- cache size and expiration;
- maximum page size and query result size;
- rate limits and retry budgets.

Use TLS, narrow CORS rules, appropriate security headers, secure cookie settings, and least-privilege service credentials. Do not expose stack traces or management information to anonymous users.

## 9. Database and deployment readiness

Use versioned schema migrations for repeatable database changes. Test migrations from an empty schema and from the supported previous version. Review backup, rollback, and compatibility policy before deploying changes that remove or rename columns.

Build the artifact once and promote the same artifact between environments when the delivery system supports it. Inject configuration at runtime. Track the exact code version and configuration revision so an incident can be tied to a deployment.

## 10. Operational checklist

Before a release, verify:

- [ ] required configuration is present and validated;
- [ ] secrets are external and not logged;
- [ ] access rules and CORS are reviewed;
- [ ] timeouts and pools are bounded;
- [ ] migrations have been tested;
- [ ] health/readiness behavior matches the hosting platform;
- [ ] logs contain useful context without sensitive values;
- [ ] alerts exist for important error, latency, and saturation signals;
- [ ] graceful shutdown and job recovery are understood;
- [ ] rollback/recovery steps are documented and practiced.

No checklist can prove that a system is safe by itself. The value is that it prompts a team to make hidden assumptions explicit and verify them in the actual runtime environment.

## 11. Common production failures

- **App starts but is not ready:** dependency is unavailable or migrations/configuration failed; keep it out of traffic and report the relevant health state.
- **Logs are too noisy:** duplicate stack traces or high-volume per-request info logs obscure real incidents.
- **Secret leaks into logs:** redact at the source, rotate the credential, and review access.
- **Pool exhaustion:** requests wait for a connection/thread; inspect queue and downstream latency rather than only increasing limits.
- **Readiness check overload:** dependency checks run too frequently or fan out on every probe; use bounded lightweight health checks.
- **Failed deployment leaves mixed schema:** plan expand/contract migrations and compatibility across rolling instances.
- **Async task disappears on restart:** durable work must be stored or queued, not held only in process memory.

## Exercises with answers

### Exercise 1: choose a health signal

Which question does readiness answer: “Should this process be restarted?” or “Should this instance receive traffic now?”

**Answer:** Readiness asks whether the instance should receive traffic. Liveness asks whether the process should be restarted.

### Exercise 2: log a failure

Why is it usually a bad idea for a repository, service, controller, and global handler all to log the same exception stack trace?

**Answer:** It creates duplicate noise and makes one failure appear several times. Log diagnostic detail at a chosen boundary and add context at other layers without repeating the entire stack trace.

### Exercise 3: pool sizing

Database requests are timing out while the pool is saturated. Is increasing the pool always the correct first action?

**Answer:** No. The database may already be overloaded, queries may be slow, or connections may be held too long. Measure wait time, query latency, database capacity, and connection ownership before changing the limit.

### Exercise 4: secret exposure

A token was printed in production logs and later removed. What should happen next?

**Answer:** Assume it was exposed: revoke/rotate it, prevent future logging, review who could access the logs, and assess whether the token was used. Removing the line does not invalidate copies.

### Exercise 5: Boot feature distinction

Does adding Spring Framework alone automatically create an Actuator health endpoint?

**Answer:** No. Actuator is a Spring Boot feature/additional component. A plain Framework app needs its own health endpoint or another operational integration.

## Challenge: prepare a small service for deployment

Create a checklist for a Spring MVC service with JDBC persistence, one remote provider, uploads, and an async report worker. Include timeouts, secrets, logs, health, shutdown, and data migrations.

### Worked solution sketch

Provide runtime values for database/provider URLs and credentials through a secret mechanism; validate required keys at startup. Set finite HTTP, database, upload-size, and worker limits. Store uploads under generated names outside executable web roots. Use versioned migrations and test them against the target database. Log structured operation IDs and dependency outcomes while redacting secrets. Expose protected readiness/liveness signals whose checks are cheap and correctly distinguish process health from dependency readiness. On shutdown, stop accepting new work, persist queued reports, drain workers within a limit, and close database/HTTP resources. Alert on error rate, latency, queue age, pool saturation, and migration failures. Record the artifact version and rehearse rollback/data compatibility steps.

## Key takeaways

- Production readiness includes safe configuration, observability, bounded resources, and a repeatable deployment process.
- Logs, metrics, traces, liveness, and readiness have distinct jobs.
- Spring Framework can integrate observability libraries, while Actuator is an additional Spring Boot feature.
- Never log credentials or sensitive request data; rotate secrets that were exposed.
- Bound connections, timeouts, queues, uploads, pages, retries, and caches.
- Test migrations, shutdown, worker recovery, and deployment behavior in a realistic environment.

## Further reading

- [Spring Framework observability](https://docs.spring.io/spring-framework/reference/integration/observability.html)
- [Spring Boot Actuator](https://docs.spring.io/spring-boot/reference/actuator/index.html)
- [Spring Boot externalized configuration](https://docs.spring.io/spring-boot/reference/features/external-config.html)
