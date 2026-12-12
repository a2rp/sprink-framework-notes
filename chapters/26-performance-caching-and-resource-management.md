# Chapter 26: Performance, Caching, and Resource Management

Performance work should begin with evidence. First decide which user-visible behavior is slow, measure where time is spent, and then change the part that matters. Caching can reduce repeated work, but it also creates stale-data and invalidation questions. This chapter introduces Spring's cache abstraction and wider resource-management habits.

## 1. Measure before optimizing

A slow request may be caused by database queries, network calls, serialization, lock contention, thread-pool saturation, or an inefficient algorithm. Record useful timings at boundaries, inspect query plans, and profile representative workloads. Do not optimize a method just because it looks complicated.

Measure realistic inputs and concurrency. A benchmark with one request and an empty database may not represent production. Establish a baseline, change one thing, and compare latency percentiles, throughput, error rates, and resource consumption.

## 2. Spring cache abstraction

Spring's cache abstraction provides annotations and interfaces while delegating storage to a cache provider. The abstraction does not define a universal distributed cache or automatic persistence. The selected provider controls expiration, eviction, concurrency, serialization, and cluster behavior.

Enable annotation-driven caching and mark a suitable method:

```java
@Configuration
@EnableCaching
class CacheConfiguration {
}

@Service
class CatalogQueryService {
    private final BookRepository books;

    CatalogQueryService(BookRepository books) {
        this.books = books;
    }

    @Cacheable(cacheNames = "books", key = "#id")
    public BookResponse find(long id) {
        return books.findResponseById(id)
                .orElseThrow(() -> new BookNotFoundException(id));
    }
}
```

On a cache hit, Spring can return the stored result without invoking the method. On a miss, it calls the method and stores the result according to the provider. Cache only values whose correctness and lifecycle are understood.

## 3. Cache keys and user-specific data

The cache key must distinguish every input that changes the result. If a result depends on tenant, locale, permission, or filter parameters, the key must include those dimensions—or the data must not be shared across callers.

Caching a response only by `bookId` can leak private fields if the response varies by user permission. Prefer caching a public domain result and applying caller-specific authorization and projection afterward, or include a safe scope dimension in the key. Never use a cache as the sole authorization check.

Avoid huge or unbounded keys derived from raw request data. Normalize and validate inputs, and understand how the provider handles key equality and serialization.

## 4. Cache invalidation

When data changes, cached values may become stale. `@CacheEvict` can remove a key after a successful update:

```java
@CacheEvict(cacheNames = "books", key = "#id")
public void updateTitle(long id, String title) {
    books.updateTitle(id, title);
}
```

A cache update may need to evict more than one key: a single-book entry, a list, search results, and counts can all depend on the changed record. `allEntries = true` clears a whole cache region, which is simple but can reduce hit rate and cause a burst of recomputation.

Decide whether eviction occurs before or after a method succeeds and whether the cache must be coordinated with a database transaction. A transaction rollback should not leave a cache describing an uncommitted value. Cache annotations are also proxy-based, so self-invocation can bypass them.

## 5. Cache consistency patterns

Common strategies include:

- **Cache aside:** application reads the cache; on miss it loads the database and populates the cache; writes update the database and evict the key.
- **Write through:** the cache/provider participates in a write path, depending on provider capabilities.
- **Time-to-live:** values expire after a duration, accepting a bounded period of staleness.
- **Explicit invalidation:** a successful change removes dependent cached entries.

No strategy is universally correct. Decide how stale a result may be, how invalidation propagates across instances, and how a cache outage affects the application. A local in-memory cache on each server can hold different values; a distributed cache can still be stale or unavailable.

## 6. Cache stampedes and capacity

When a popular key expires, many requests can miss simultaneously and all load the same expensive data. This is a cache stampede. Depending on requirements, use provider-level loading/locking, request coalescing, jittered expiration, or a safe stale-while-revalidate strategy. Keep a bound on how many recomputations can run at once.

Limit cache size and choose eviction behavior. An unbounded cache is a memory leak with a convenient API. Monitor hit/miss rates, evictions, load duration, errors, and memory.

## 7. Thread and connection pools

Databases and HTTP clients use pools or other bounded resources. Too many concurrent operations can exhaust the downstream system; too few can queue requests. Size pools based on measured workload, downstream capacity, and timeout budget. A pool-acquisition timeout should be visible as a capacity signal, not hidden by unlimited threads.

Set finite connection and response timeouts. Close streams and other resources with structured cleanup. Avoid holding database connections while waiting on slow remote calls. Use try-with-resources for resources your code directly opens.

## 8. Avoid wasteful data loading

Return only required fields. Paginate large lists. Avoid loading entire files or result sets into memory when a streaming approach fits. In JPA, understand fetch behavior and prevent N+1 queries. In JDBC, use the right indexes and inspect query plans. Reduce repeated serialization of very large object graphs.

An optimization such as lazy loading can reduce initial work but may add hidden queries later. Measure the full request path, not just the first repository call.

## 9. HTTP caching

For public or safely cacheable HTTP representations, response headers such as `Cache-Control`, `ETag`, and `Last-Modified` can let clients or proxies reuse data. This is different from an internal Spring method cache. User-specific responses should have appropriate private/no-store directives or carefully scoped cache keys. Never let a shared proxy reuse a response that contains one user's private data for another.

Use conditional requests where useful: a client can send an entity tag and the server may respond that the representation has not changed. Configure and test headers at the HTTP boundary.

## 10. Testing cached behavior

Test a cache hit, a cache miss, and invalidation after a write. Clear caches between tests so one test does not affect another. Test the actual provider behavior if expiration, serialization, or cross-instance consistency matters; a mock cache does not prove a Redis or distributed provider configuration works.

Avoid asserting only an internal call count unless it is part of the performance contract. Assert returned values remain correct after updates and authorization boundaries remain intact.

## Exercises with answers

### Exercise 1: identify stale data

An update changes a book title, but cached book detail still shows the old title. Which cache operation is likely missing?

**Answer:** The update path likely needs to evict or refresh the cached book key (and any dependent search/list keys) after the database update succeeds.

### Exercise 2: key scope

A response contains fields visible only to a librarian, but the cache key is only the book ID. What can go wrong?

**Answer:** A response cached by a privileged user may be returned to a reader. Include the permission/tenant scope in the cache design or cache a public representation and authorize/project per request.

### Exercise 3: unbounded cache

Search keys contain arbitrary user input and are never evicted. What resource risk exists?

**Answer:** Unique searches can create unbounded cache entries and consume memory. Bound cache size, normalize keys, use expiration, or avoid caching high-cardinality queries.

### Exercise 4: cache outage

Should the service always return a cached result after a cache error, even if the value may be private or stale?

**Answer:** No. Fallback behavior must respect data freshness and authorization. Cache failure policy should be explicit; loading from the source of truth may be appropriate if capacity allows.

### Exercise 5: measure first

A request is slow. Why not immediately add `@Cacheable` to every repository method?

**Answer:** The bottleneck may not be repeated reads, and caching introduces stale-data, invalidation, memory, and security risks. Measure first and cache a stable, well-scoped result only when evidence supports it.

## Challenge: cache book details safely

Design a cache for public book details, then update and delete behavior. Include key choice, invalidation, tenant/user considerations, provider bounds, and tests.

### Worked solution sketch

Cache a public `BookResponse` by stable book ID with a bounded cache and finite TTL. Do not include private fields in the shared value. Invalidate the detail key and any list/search regions after a committed update or deletion; if transaction ordering matters, evict after commit using the application's transaction/event mechanism. Verify that user-specific projections are not served from the shared cache. Tests cover first load, subsequent hit, update then fresh response, delete then not-found behavior, and cache clearing between test cases. Production monitoring records hit rate and load failures without high-cardinality labels.

## Key takeaways

- Measure the real bottleneck before optimizing.
- Spring's cache annotations are an abstraction; provider behavior determines storage and eviction.
- Cache keys must include all dimensions that affect the result, especially authorization scope.
- Every cache needs a freshness and invalidation policy and a memory bound.
- Internal caches and HTTP caches are separate layers with different security implications.
- Test correctness after writes, not only whether a cache hit occurred.

## Further reading

- [Spring cache abstraction](https://docs.spring.io/spring-framework/reference/integration/cache.html)
- [Cache annotations](https://docs.spring.io/spring-framework/reference/integration/cache/annotations.html)
- [HTTP caching in Spring MVC](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-caching.html)
