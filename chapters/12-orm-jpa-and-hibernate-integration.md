# Chapter 12: ORM, JPA, and Hibernate Integration

JDBC works directly with SQL and rows. Object-Relational Mapping (ORM) maps relational rows to Java objects. The Jakarta Persistence API (JPA) defines a standard programming model for persistence; Hibernate is a popular JPA provider that implements it. Spring Framework integrates with JPA providers and helps coordinate them with the application context and transaction infrastructure.

Keep the products distinct:

- **JPA** is a persistence specification and API.
- **Hibernate** is an implementation/provider of that API, with additional features of its own.
- **Spring ORM support** integrates persistence technologies with Spring.
- **Spring Data JPA** is a separate project that builds repository abstractions on top of JPA; it is not the same thing as Spring Framework's core ORM integration.

This chapter focuses on the object model and basic EntityManager use. Transaction boundaries are covered in the next chapter.

## 1. Entity mapping

An entity is a Java object associated with persisted data. A simple entity might look like:

```java
@Entity
@Table(name = "books")
public class BookEntity {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 160)
    private String title;

    protected BookEntity() {
        // Required by many JPA providers for entity construction.
    }

    public BookEntity(String title) {
        this.title = title;
    }

    public Long getId() { return id; }
    public String getTitle() { return title; }
}
```

The JPA provider uses mapping metadata to connect the class and table. The primary key identifies a row. A generated ID strategy is database/provider dependent; choose one that fits your database. A no-argument constructor is required for portable entity construction in common JPA usage and is often `protected` so application code does not create incomplete entities casually.

Keep fields and accessors intentional. Avoid automatically generating `equals`, `hashCode`, and `toString` across every relationship: entity identity and lazy associations can make those methods surprising or recursively expensive. Model your domain invariants rather than treating an entity as an unrestricted bag of fields.

## 2. The EntityManager

`EntityManager` is the JPA API for working with a persistence context. It can persist new entities, find by ID, remove managed entities, and execute queries.

```java
@Repository
class JpaBookStore {
    @PersistenceContext
    private EntityManager entityManager;

    BookEntity find(long id) {
        return entityManager.find(BookEntity.class, id);
    }

    void add(BookEntity book) {
        entityManager.persist(book);
    }
}
```

This snippet assumes the application has configured a JPA provider, entity manager factory, and transaction infrastructure. Spring's JPA integration can provide a shared, transaction-aware EntityManager reference for a managed component. Plain `new JpaBookStore()` will not perform that injection.

## 3. Persistence context and entity states

An entity may be:

- **new/transient:** not yet associated with a persistence context;
- **managed:** tracked by the current persistence context;
- **detached:** was once managed but is no longer tracked;
- **removed:** marked for deletion from persisted storage.

When an entity is managed, the provider tracks changes. In a transaction, it can synchronize changes to the database during flush/commit. This is why a field assignment to a managed entity may eventually issue an SQL update even if you did not call an explicit repository `save()` method. The exact timing and SQL are provider/database concerns; understand the unit-of-work behavior before relying on it.

Do not pass managed entities as if they were stable API response objects. A persistence context has a lifetime and lazy relations may need it to load data. Convert to a DTO at the application boundary.

## 4. JPQL and parameterized queries

JPQL queries entity types and their properties, not necessarily raw table names and columns:

```java
List<BookEntity> findByTitle(String title) {
    return entityManager.createQuery(
            "select b from BookEntity b where b.title = :title",
            BookEntity.class)
        .setParameter("title", title)
        .getResultList();
}
```

Named parameters make the query easier to read and bind user values safely. Avoid concatenating request input into JPQL. A native SQL query may be appropriate for database-specific needs, but it couples the code to a particular SQL dialect and should be tested against the target database.

## 5. Mapping relationships carefully

JPA supports relationships such as one-to-many and many-to-one. For example, many books can be associated with one publisher. Relationship mappings define ownership, join columns, and fetch behavior. Those choices affect how data is loaded and persisted.

Avoid creating a large object graph without understanding its SQL cost. Accessing a lazy relation repeatedly in a loop may cause an N+1 query pattern: one query loads the list, then another query per item loads its relation. Fetch plans, explicit queries, and DTO projections can address this, but should be selected based on measured use cases.

For bidirectional relationships, designate the owning side correctly. Updating only the inverse collection may not update the foreign key. Keep helper methods that maintain both sides consistent if the domain needs a bidirectional in-memory relationship.

## 6. Cascades and deletion behavior

Cascade settings propagate certain persistence operations from one entity to related entities. `CascadeType.ALL` is powerful and often too broad. If a book references a shared publisher, deleting a book should not automatically delete the publisher. Select cascade operations based on true ownership and lifecycle. Do not use cascading as a shortcut to make a graph “save itself” without understanding what may be removed or persisted.

Database foreign keys remain important. ORM metadata does not make the database irrelevant. Constraints protect data when another process writes to the database or concurrent operations race.

## 7. Entity versus DTO

Entities model persistence and are managed by a persistence context. DTOs define an input or output shape at a system boundary. They may look similar but serve different purposes.

```java
public record BookResponse(long id, String title) {}

BookResponse toResponse(BookEntity entity) {
    return new BookResponse(entity.getId(), entity.getTitle());
}
```

The DTO prevents accidental exposure of internal columns and avoids serializing lazy object graphs. Use an ordinary immutable class if records are not supported by the chosen Java baseline.

## 8. Spring ORM integration versus Spring Data

Spring Framework can configure and integrate an `EntityManagerFactory`, an `EntityManager`, and a JPA transaction manager. It also provides support to translate certain persistence exceptions into Spring's data-access exception hierarchy when configured.

Spring Data JPA can generate repository implementations from interfaces and method conventions. That convenience is useful, but it is another project layer. In a Framework-focused application without Spring Data, you can write a DAO/repository that calls `EntityManager` directly. Learning both layers helps you understand what is generated and where custom query behavior belongs.

## 9. Common ORM mistakes

- **Missing entity registration:** the provider does not know about an entity, so schema/query operations fail.
- **No active transaction:** write operations may fail or behave differently than expected. Add a deliberate transaction boundary in the service layer.
- **Detached entity confusion:** changes to a detached object are not automatically tracked by the original persistence context.
- **Lazy load after context closes:** code accesses a relation after the persistence context is no longer available.
- **N+1 queries:** a loop triggers one query per related object.
- **Over-cascading:** deleting an object removes data it does not own.
- **Entity in API response:** internal fields or lazy graphs leak into JSON and create unstable contracts.
- **Assuming database schema is managed automatically:** production schema evolution should use reviewed migrations, not rely on accidental ORM schema generation.

## Exercises with answers

### Exercise 1: name the layers

Which is the specification, which is a provider, and which adds repository abstractions: JPA, Hibernate, or Spring Data JPA?

**Answer:** JPA is the persistence API/specification; Hibernate is a provider implementing JPA; Spring Data JPA adds repository abstractions on top of JPA.

### Exercise 2: entity state

An entity is loaded in a transaction and its title is changed. Why might no explicit update call be necessary for the provider to persist the change?

**Answer:** The entity is managed in the persistence context. The provider tracks its changes and can synchronize them with the database during flush or transaction commit.

### Exercise 3: choose API boundary

Should a controller return a JPA entity with lazy author and publisher relations directly as JSON?

**Answer:** Usually not. Map the entity to a response DTO so the API contract is explicit, internal persistence fields are not exposed, and serialization does not trigger unpredictable lazy loads.

### Exercise 4: cascade choice

A book references a publisher shared by many books. Should removing one book automatically cascade removal to the publisher?

**Answer:** No. The publisher has an independent shared lifecycle. Cascading remove would risk deleting data still needed by other books.

### Exercise 5: identify N+1

One query loads 100 books, then each book's author access triggers one additional query. What pattern is this?

**Answer:** N+1 queries: one initial query plus a separate query for each result's related data. Choose a fetch strategy or projection that loads the needed data efficiently.

## Challenge: create a safe persistence-to-API mapping

Map a managed `BookEntity` into a response DTO containing only ID and title. Ensure the response does not expose database internals or traverse unrelated lazy relationships. Describe a test for the mapping.

### Worked solution

Use an explicit mapper that reads only `getId()` and `getTitle()`. The response DTO has exactly those fields and contains no entity reference. A unit test can create an entity with a known ID/title and assert the DTO values. A web integration test can additionally verify the JSON response contains those fields and omits internal columns and relationships.

## Key takeaways

- JPA defines an API; a provider such as Hibernate performs the ORM work.
- Spring Framework integrates JPA with its container and transaction infrastructure; Spring Data JPA is an additional repository abstraction.
- Entities participate in a persistence context and have lifecycle states.
- Use parameterized JPQL and deliberate relationship, fetch, and cascade mappings.
- Convert entities to DTOs at application boundaries.
- Test database mappings against a representative database and control schema changes with migrations.

## Further reading

- [Spring ORM integration](https://docs.spring.io/spring-framework/reference/data-access/orm.html)
- [JPA with Spring](https://docs.spring.io/spring-framework/reference/data-access/orm/jpa.html)
- [Persistence context and EntityManager API](https://jakarta.ee/specifications/persistence/)
