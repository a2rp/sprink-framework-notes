# Chapter 20: Async Processing, Scheduling, and Events

Some work should not block a web request: sending a report, rebuilding a cache, or processing a batch. Other work should run on a schedule. Spring provides annotations and task abstractions for these jobs, but asynchronous execution changes error handling, thread usage, and consistency. Treat it as an operational design decision, not a one-word performance switch.

## 1. Synchronous versus asynchronous work

In synchronous code, a method call returns after the work finishes. In asynchronous code, a caller can receive a task handle or acknowledgment while work continues elsewhere.

```text
synchronous: request → work completes → response
asynchronous: request → task accepted → response; worker performs task later
```

Async work is appropriate when the caller does not need the result immediately and the system can track failures or retries. If the client must know whether the action succeeded before receiving a response, ordinary synchronous handling may be clearer.

## 2. Enable and configure async execution

`@Async` uses a task executor through Spring's proxy infrastructure. Enable it and configure an executor intentionally:

```java
@Configuration
@EnableAsync
class TaskConfiguration {
    @Bean
    Executor applicationExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(4);
        executor.setMaxPoolSize(8);
        executor.setQueueCapacity(100);
        executor.setThreadNamePrefix("app-worker-");
        executor.initialize();
        return executor;
    }
}
```

Pool sizes and queue capacity are examples, not universal production values. Measure workload, downstream limits, memory, and latency. An unbounded queue can grow until memory is exhausted. A bounded queue requires a clear rejection/back-pressure policy.

## 3. `@Async` method example

```java
@Service
class ReportService {
    @Async("applicationExecutor")
    public CompletableFuture<ReportResult> generate(long reportId) {
        ReportResult result = doWork(reportId);
        return CompletableFuture.completedFuture(result);
    }
}
```

The caller receives a `CompletableFuture` representing eventual completion. For a fire-and-forget operation, a `void` return may be used, but error handling then requires an `AsyncUncaughtExceptionHandler` or another reporting mechanism. A future lets the caller inspect completion or failure, but that does not automatically make a long-running job durable across application restarts.

Because `@Async` is commonly proxy-based, the call must go through the Spring-managed proxy. Calling an `@Async` method from another method on the same object may run synchronously due to self-invocation. Move the task boundary to a separate bean or call it through the injected collaborator.

## 4. Async failures and task status

The HTTP request may finish before an asynchronous task fails. The original request can no longer receive the worker's later exception as its own response. Record task identity, status, start/end times, and failure information in an appropriate place. Provide an operational route or status query if users need to observe progress.

For important jobs, persist the task request before acknowledging it or use a durable queue. In-memory `@Async` work can be lost if the process stops. Decide whether retry is safe; repeated side effects need idempotency or deduplication.

Do not catch every exception and mark the task successful. Record a failed state, expose a useful safe message, and retain protected diagnostics for operators.

## 5. Context and thread boundaries

An async method runs on another thread. Thread-local values such as security context, request attributes, MDC logging context, and transaction state do not automatically behave like ordinary method parameters across that boundary. Use supported task decorators or explicitly pass the small amount of required context. Do not pass servlet request/response objects to background workers and assume they remain valid after the response completes.

Pass immutable command data such as a report ID, user ID, and locale rather than a large mutable web object. Re-check authorization when a delayed job performs sensitive work; the original request context may be gone or the user's permissions may have changed.

## 6. Scheduling basics

Enable scheduling and declare a scheduled method:

```java
@Configuration
@EnableScheduling
class SchedulingConfiguration {
}

@Component
class CatalogCleanupJob {
    @Scheduled(fixedDelayString = "PT10M")
    public void cleanExpiredRecords() {
        // Find and remove only records that are safe to expire.
    }
}
```

Scheduling syntax and duration support depend on the version and attribute used. A fixed delay measures from the completion of one run to the start of the next; fixed-rate scheduling targets a regular interval. A cron schedule expresses calendar-based timing. Choose the syntax that matches the requirement and configure the time zone when calendar boundaries matter.

Scheduled methods should be small entry points that delegate to a service. Give them clear timeouts and failure handling. A slow task can hold resources and affect later executions.

## 7. Multiple application instances

If an application runs three replicas, each instance may run its own scheduled task. This can perform the same cleanup three times or send duplicate messages. A local scheduler is not a distributed scheduler.

Possible strategies include a single dedicated worker, a distributed lock with expiry and recovery rules, a durable job system, or making the job safely idempotent. Decide what happens if a node crashes while holding a lock and how missed schedules are recovered. Test the deployment topology, not only one local process.

## 8. Transactions and scheduled work

A scheduled method can call a transactional service. Keep transaction boundaries around each sensible unit of database work rather than one transaction around a long batch that processes millions of rows. A batch can process chunks, commit progress, and resume after failure.

Do not assume a transaction opened on the scheduling thread also covers work submitted asynchronously to a worker thread. Thread boundaries change transaction context. Put the transaction on the worker's managed service operation and verify it through tests.

## 9. Event listeners and asynchronous listeners

An application event listener is normally part of the event-publishing flow unless asynchronous event execution is configured. Making it asynchronous changes when errors occur and what state is visible. For critical cross-process delivery, use durable messaging rather than an in-memory event alone. Chapter 07 covers event semantics; this chapter emphasizes the additional lifecycle consequences of async execution.

## 10. Monitoring and graceful shutdown

Monitor queue depth, active threads, rejection counts, task duration, failures, and schedule lag. A worker pool that is always saturated is a capacity or downstream bottleneck, not a reason to blindly increase thread counts.

During shutdown, decide whether to wait for in-flight tasks, cancel them, or persist pending work. Configure graceful shutdown behavior according to the application contract. Important work should not exist only in volatile memory if it must survive process termination.

## Exercises with answers

### Exercise 1: choose sync or async

The caller must display a final report total before responding. Is fire-and-forget async a good fit?

**Answer:** No. The caller needs the result before completing. A synchronous call is clearer unless the API is redesigned to acknowledge a job and provide a later status/result endpoint.

### Exercise 2: proxy boundary

An `@Async` method is called through `this.sendReport()`. Why might it run synchronously?

**Answer:** The internal call bypasses the Spring proxy that applies async interception. Move the operation to a separate managed bean or call through the injected proxy boundary.

### Exercise 3: capacity planning

What is one risk of using an unbounded async queue?

**Answer:** If work arrives faster than it completes, queued tasks can grow without limit and exhaust memory. Use a bounded queue and define what happens when it is full.

### Exercise 4: multiple replicas

A cleanup job is configured on every application replica. What duplicate-work risk exists?

**Answer:** Each replica may run the same cleanup at the same time. Use a single worker/distributed coordination or make operations safe and idempotent.

### Exercise 5: transaction propagation across threads

A request thread starts a transaction and submits work to an executor. Does the worker automatically participate in the same transaction?

**Answer:** No. Transactions are generally associated with the executing thread/resource context. Put a transaction boundary on the worker's managed operation and design coordination explicitly.

## Challenge: build a report-job workflow

Design an endpoint that accepts a report request and returns quickly, then a background worker that processes it. Include job ID, status tracking, failure handling, duplicate protection, and shutdown considerations.

### Worked solution sketch

The endpoint validates and authorizes a request, persists a job row with a unique idempotency key and `QUEUED` status, then returns `202 Accepted` with a job-status URL. A worker claims a job, marks it `RUNNING`, processes bounded chunks in transactions, and records `SUCCEEDED` or `FAILED` with safe details. Retries use the same job identity and avoid duplicate output. Operators monitor queue age and failures. Shutdown stops accepting new work and either drains active tasks within a limit or leaves durable queued jobs for the next instance.

## Key takeaways

- Async work returns before completion, so its errors and status need another path.
- Configure bounded executors and define overload behavior.
- Proxy-based `@Async` requires calls through the proxy; self-invocation can bypass it.
- Thread-local request and transaction context do not automatically cross threads.
- Schedulers often run once per application instance; account for replicas and retries.
- Important jobs need durable tracking, idempotency, monitoring, and shutdown policy.

## Further reading

- [Task execution and scheduling](https://docs.spring.io/spring-framework/reference/integration/scheduling.html)
- [Annotation-driven scheduling](https://docs.spring.io/spring-framework/reference/integration/scheduling.html#scheduling-annotation-support)
- [Spring application events](https://docs.spring.io/spring-framework/reference/core/beans/context-introduction.html#context-functionality-events)
