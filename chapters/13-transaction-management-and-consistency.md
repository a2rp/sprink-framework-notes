# Chapter 13: Transaction Management and Consistency

A transaction groups related data operations into one unit. If a multi-step operation succeeds, the database commits the changes; if it fails under the configured rollback rules, the transaction can roll them back. Spring offers a consistent transaction abstraction for JDBC and ORM integrations, but it cannot make incorrect boundaries or unsafe concurrency disappear.

## 1. Why transactions matter

Suppose a library records a loan by inserting a loan row and marking a book unavailable. If the insert succeeds but the update fails, the database can be left inconsistent. Both writes should succeed together or fail together.

The classic ACID properties are:

- **Atomicity:** the grouped operation is treated as all-or-nothing.
- **Consistency:** constraints and rules remain satisfied before and after the transaction.
- **Isolation:** concurrent operations are separated according to the chosen isolation level.
- **Durability:** committed changes survive according to database guarantees.

The database provides transaction mechanics, while the application decides which operations belong together.

## 2. Put the boundary around an application operation

Transactions commonly belong around a service operation that represents one unit of work:

```java
@Service
class LoanService {
    private final BookRepository books;
    private final LoanRepository loans;

    LoanService(BookRepository books, LoanRepository loans) {
        this.books = books;
        this.loans = loans;
    }

    @Transactional
    public LoanId borrow(long bookId, MemberId memberId) {
        Book book = books.findById(bookId)
                .orElseThrow(() -> new BookNotFoundException(bookId));
        if (!book.isAvailable()) {
            throw new BookUnavailableException(bookId);
        }
        book.markUnavailable();
        loans.insert(bookId, memberId);
        return loans.latestId();
    }
}
```

The annotation asks Spring's transaction infrastructure to wrap the call. The transaction manager coordinates commit or rollback. The repository methods perform the actual persistence operations. In a real design, returning the inserted ID should be implemented safely, such as using a generated-key result rather than querying a global “latest ID.”

The boundary should cover all related writes. If the transaction is placed on each tiny repository call independently, one may commit before a later operation fails.

## 3. How proxy-based `@Transactional` applies

In common Spring setups, declarative transaction management uses a proxy/interceptor. A call enters the proxy, a transaction is started or joined, the target method runs, and the interceptor commits or rolls back based on its outcome.

This means:

- the object should be created and used as a Spring-managed bean;
- a call generally must pass through the proxy;
- self-invocation through `this` can bypass the transaction advice;
- direct construction with `new` does not install a Spring transaction proxy.

If the annotation appears to have no effect, verify the transaction manager, bean registration, call path, and configured persistence resource. Chapter 09 explains proxy boundaries.

## 4. Rollback rules

Spring's default declarative rollback behavior traditionally rolls back for unchecked exceptions (`RuntimeException`) and `Error`, but not every checked exception. An application can configure rollback rules, for example:

```java
@Transactional(rollbackFor = IOException.class)
public void importBooks() throws IOException {
    // multiple related writes
}
```

Choose rollback behavior deliberately. If a method catches an exception and returns normally, the transaction interceptor may treat the call as successful unless the transaction has been marked rollback-only. Avoid catching persistence errors and pretending a partial operation succeeded.

Do not use exceptions as ordinary conditional control flow when a normal result type communicates the case more clearly. Conversely, do not swallow an exception that signals the transaction cannot safely commit.

## 5. Propagation

Propagation describes what happens when a transactional method is called while a transaction already exists. The common `REQUIRED` behavior joins an existing transaction or creates one if needed. Other modes can create a separate transaction or run without one, but they change consistency semantics.

`REQUIRES_NEW`, for example, can suspend an outer transaction and commit an inner operation independently. That can be useful for some audit or recovery records, but it can also produce a committed inner record even when the outer business operation rolls back. Use it only when independent commit is intended and well tested.

Do not add propagation settings merely because an example contains them. Start with the default and add a different policy only after explaining the failure scenario it solves.

## 6. Read-only transactions

`@Transactional(readOnly = true)` communicates that a transaction is intended for reads and may allow optimizations with certain transaction managers/providers. It is not a universal authorization mechanism, and it should not be treated as a guarantee that writes are impossible. Use it as a hint and verify behavior with the selected stack.

## 7. Isolation and concurrent operations

Isolation settings define how transactions observe concurrent changes. Higher isolation can reduce anomalies but may reduce throughput or increase locking. The database determines supported behavior, so test with the database used in production.

Consider two requests trying to borrow the same book at once. Both may read “available” before either updates it. A plain application check can therefore be insufficient. Possible safeguards include:

- a conditional atomic update such as `UPDATE books SET available = false WHERE id = ? AND available = true`, then checking affected rows;
- a database constraint that prevents duplicate active loans;
- optimistic locking with a version column;
- pessimistic row locks when justified by contention and consistency needs.

Optimistic locking commonly uses a version field:

```java
@Version
private long version;
```

The provider detects if another transaction changed the entity since it was read and can report a conflict. The application must decide whether to ask the caller to retry, show a conflict, or re-read and recalculate.

## 8. Keep transactions focused

Long-running transactions hold database resources and can increase lock contention. Avoid waiting on a slow external API while holding a database transaction open unless the design has a strong reason. A database transaction cannot atomically roll back an email that has already been sent or a remote HTTP operation that already succeeded.

For reliable external side effects, consider recording an intent in the database within the same transaction and processing it asynchronously after commit, using an outbox or another durable coordination design. That requires idempotency and retry handling; it is not solved by adding `@Transactional` around a method that also calls a remote service.

## 9. Transaction manager and resources

The selected transaction manager must coordinate the resource used by the operation. JDBC and JPA can each have transaction managers; applications need consistent configuration so data access participates in the intended transaction. Mixing two independent databases or a database plus a message broker usually requires distributed coordination or an application-level consistency strategy.

When a repository operation seems to commit unexpectedly, check whether it is using the same data source/entity manager and transaction manager as the service boundary. Also check whether the service call crossed the proxy and whether an exception was caught.

## 10. Testing commit and rollback behavior

Test important transactional behavior against the database integration you use. A useful test can perform two writes, force a failure after the first, and assert that neither change remains. Another test can verify a uniqueness constraint under duplicate input.

Tests annotated as transactional may automatically roll back at the end, which is convenient for cleanup. But a test that always rolls back does not prove that production commit behavior works. Include a test path that verifies committed behavior when it matters.

## Exercises with answers

### Exercise 1: choose the boundary

An operation inserts an invoice and decreases inventory. Where should the transaction normally cover the operation?

**Answer:** At the service/application operation that coordinates both writes, so they can commit or roll back together. Separate repository calls should participate in that boundary.

### Exercise 2: annotation with no effect

`@Transactional` is on a method called by another method in the same class using `this.save()`. What is a likely issue?

**Answer:** The call bypasses the proxy, so transaction advice may not run. Move the transactional operation to a separate Spring-managed collaborator or redesign the call boundary.

### Exercise 3: exception caught inside the method

A transactional method catches a database exception, logs it, and returns normally. Why can this be dangerous?

**Answer:** The transaction interceptor may see a normal return and attempt to commit, or application code may report success despite a failed operation. Propagate or deliberately mark rollback-only and return an accurate outcome.

### Exercise 4: concurrent availability check

Two requests both see `available=true` before either records a loan. Why can a service-level check alone fail to prevent duplicate loans?

**Answer:** The reads and writes can interleave. Both requests can pass the check. Use an atomic conditional update, a constraint, locking, or another transaction-safe strategy and handle conflicts.

### Exercise 5: external email in transaction

Why does a database rollback not retract an email sent during the transaction?

**Answer:** The email system is external to the database transaction. Once sent, it is a separate side effect. Coordinate after commit or use a durable outbox/async design where appropriate.

## Challenge: make borrowing concurrency-safe

Design a borrow operation that prevents two simultaneous requests from borrowing the same copy. Explain how it updates availability, records the loan, and reports a conflict when another request wins the race.

### Worked solution sketch

Within a transaction, execute a conditional update that marks the row unavailable only if it is still available. If the update count is zero, return or throw a conflict outcome. If exactly one row changes, insert the loan record in the same transaction. A database constraint should also prevent duplicate active loans if the model permits expressing that invariant. Test two attempts against the real database behavior and verify that only one succeeds. The exact lock/constraint design depends on schema and database capabilities.

## Key takeaways

- A transaction should surround one meaningful unit of related data work.
- Proxy-based transaction advice requires a Spring-managed call through the proxy.
- Rollback rules, propagation, and read-only hints change behavior; select them intentionally.
- Application checks alone may not protect invariants under concurrent requests.
- External services are not rolled back with a database; use durable coordination when consistency requires it.
- Test both commit and rollback outcomes using the actual persistence stack.

## Further reading

- [Spring transaction management](https://docs.spring.io/spring-framework/reference/data-access/transaction.html)
- [Declarative transaction annotations](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html)
- [Transaction propagation](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-propagation.html)
