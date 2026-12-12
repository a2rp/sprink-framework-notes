# Chapter 11: Spring JDBC and Data Access

Relational databases are accessed through connections and SQL. Correctly opening and closing connections, binding parameters, mapping result rows, and translating failures takes repetitive care. Spring JDBC keeps those responsibilities organized while leaving SQL visible. This chapter introduces `DataSource`, `JdbcTemplate`, row mapping, safe parameters, and repository design.

## 1. A database connection source

A `DataSource` is a standard abstraction for obtaining database connections. In a deployed application it is often backed by a connection pool, which reuses connections instead of creating a new physical connection for every operation. Keep database URL and credentials in external configuration, not in repository source code.

Spring's `JdbcTemplate` uses the configured data source and handles much of the repetitive resource management. The repository still needs to decide which SQL to run and how database rows map to application data.

## 2. Define a repository contract

Keep the persistence boundary behind an interface when the application benefits from alternate implementations or focused unit tests:

```java
public interface BookRepository {
    List<Book> findAll();
    Optional<Book> findById(long id);
    long insert(String title, String author);
}
```

The `Optional` return makes absence explicit. A method returning `null` could also be used in older code, but callers must know that convention. Choose one style and apply it consistently.

## 3. Map rows with `RowMapper`

JDBC returns rows and columns. A `RowMapper<T>` turns one result row into an object:

```java
final class BookRowMapper implements RowMapper<Book> {
    @Override
    public Book mapRow(ResultSet result, int rowNumber) throws SQLException {
        return new Book(
                result.getLong("id"),
                result.getString("title"),
                result.getString("author"));
    }
}
```

Use stable column names or aliases. If the SQL changes a selected column alias but the mapper still expects the old name, the mapping fails. Keep row mapping straightforward; complex domain decisions belong in a service or domain constructor rather than being hidden inside a generic mapper.

## 4. Read multiple rows

```java
@Repository
final class JdbcBookRepository implements BookRepository {
    private final JdbcTemplate jdbc;
    private final RowMapper<Book> mapper = new BookRowMapper();

    JdbcBookRepository(JdbcTemplate jdbc) {
        this.jdbc = jdbc;
    }

    @Override
    public List<Book> findAll() {
        return jdbc.query(
                "SELECT id, title, author FROM books ORDER BY title",
                mapper);
    }

    // Other methods below...
}
```

`query` runs a query and maps each returned row. SQL ordering should be explicit when a stable order matters. Do not assume a relational database returns rows in insertion order without an `ORDER BY` clause.

## 5. Query with parameters safely

Never build SQL by concatenating user input:

```java
// Unsafe: do not do this with request input.
String sql = "SELECT id FROM books WHERE title = '" + title + "'";
```

Concatenation can create SQL injection vulnerabilities and quoting bugs. Use placeholders:

```java
List<Book> findByTitle(String title) {
    return jdbc.query(
            "SELECT id, title, author FROM books WHERE title = ?",
            mapper,
            title);
}
```

The placeholder is bound as a value, not parsed as SQL syntax. Parameter binding does not let you bind table or column identifiers; if a user can choose a sort column, map an allowlisted choice to a known SQL fragment rather than inserting arbitrary input into the query.

## 6. Named parameters for readability

When a query has multiple values, `NamedParameterJdbcTemplate` can make the mapping easier to read:

```java
MapSqlParameterSource params = new MapSqlParameterSource()
        .addValue("title", title)
        .addValue("author", author);

namedJdbc.update(
        "INSERT INTO books(title, author) VALUES (:title, :author)",
        params);
```

Named placeholders reduce the chance of accidentally swapping positional parameters. They do not remove the need for validation or safe SQL design.

## 7. Insert and update data

An `update` call can execute an insert, update, or delete statement and return the number of affected rows:

```java
int updateTitle(long id, String title) {
    return jdbc.update(
            "UPDATE books SET title = ? WHERE id = ?",
            title,
            id);
}
```

If the result is `0`, no row matched that ID. The service can decide whether that means “not found” or another outcome. For generated IDs, use the database/framework-supported generated-key mechanism; do not guess that the inserted row will always receive a particular identifier.

## 8. Read one row and model absence

`queryForObject` is useful when exactly one result is expected. Its no-result behavior is an exception, so decide whether that is appropriate for the repository contract:

```java
Optional<Book> findById(long id) {
    List<Book> matches = jdbc.query(
            "SELECT id, title, author FROM books WHERE id = ?",
            mapper,
            id);
    return matches.stream().findFirst();
}
```

For a small demonstration, querying a list and taking the first is explicit. A production implementation may use a single-result API and translate its “no row” exception to `Optional.empty()`. Do not accidentally treat duplicate rows as a normal result when the database is supposed to enforce uniqueness.

## 9. Data access exceptions

Spring JDBC translates many low-level JDBC exceptions into a consistent unchecked data-access exception hierarchy. That helps application code avoid vendor-specific exception handling in every repository method. It does not mean all failures are equivalent. A constraint violation, unavailable database, invalid SQL, and timeout require different operational responses.

Catch exceptions where the application can add meaningful behavior, such as translating a known constraint conflict into a domain result. Avoid catching broad exceptions in a repository and returning an empty list; that would make “database is broken” look like “there are no books.”

## 10. Repository and service responsibilities

The repository should express persistence operations. The service should coordinate application rules and work. For example:

```text
controller → CatalogService → BookRepository → JdbcTemplate → DataSource
```

The controller should not contain SQL. The repository should not decide whether a user is authorized. The service can validate business behavior and translate missing data into an application-level outcome.

## 11. Test strategy

Unit-test a service with a fake repository when testing business rules. Test the JDBC repository against a known test database when verifying SQL and mapping. A mock of `JdbcTemplate` may test that a particular call is made, but it cannot prove the SQL is correct for the actual database dialect.

Use schema setup that matches the test environment and clean or isolate test records. Avoid relying on production data. Test edge cases such as no rows, duplicate constraints, and an update that affects zero rows.

## Exercises with answers

### Exercise 1: identify SQL injection risk

Why is `"... WHERE title = '" + title + "'"` unsafe when `title` comes from a request?

**Answer:** Input can change the structure of the SQL, potentially exposing or modifying data. It can also break quoting. Use a bound placeholder such as `WHERE title = ?` and pass the title as a parameter.

### Exercise 2: understand update count

An update statement returns `0` affected rows. What could that mean?

**Answer:** No row matched the condition, such as an ID that does not exist. It may mean not found, but the service should interpret it according to the application's contract.

### Exercise 3: ordering

The `findAll()` method should always return books alphabetically. What must the SQL include?

**Answer:** An explicit `ORDER BY title` clause (with a defined collation/case rule if needed). Relational tables have no guaranteed natural row order.

### Exercise 4: absence versus outage

Why should a repository not catch every database exception and return an empty list?

**Answer:** It confuses a database failure with a legitimate query that returned no rows, hiding operational problems and possibly causing users to act on false information.

### Exercise 5: choose test level

You want to verify that a SQL column alias is mapped to the correct Java field. Is a service unit test enough?

**Answer:** No. That test does not execute the SQL or row mapper against a database. Use a repository integration test with a representative test schema and database.

## Challenge: implement safe lookup by ID

Implement `Optional<Book> findById(long id)`. Use a parameterized query, map the result, and return empty when no row exists. Write one test for an existing ID and one for a missing ID.

### Worked solution sketch

Run a query with `WHERE id = ?`, pass `id` as a bound parameter, and map rows using `BookRowMapper`. Return the first match as an `Optional`. In an integration test, insert a known book, query its generated ID, and assert the title. Query a different ID and assert `Optional.empty()`. Use a test database and transaction/cleanup strategy so the test is isolated.

## Key takeaways

- `DataSource` provides connections; `JdbcTemplate` manages repetitive JDBC mechanics.
- Keep SQL visible in the repository and map rows with focused `RowMapper` logic.
- Bind all user-supplied values as parameters; never concatenate them into SQL.
- Check affected-row counts and define missing-data behavior intentionally.
- Do not disguise database failures as empty results.
- Use a real test database to validate SQL and mappings.

## Further reading

- [Spring JDBC](https://docs.spring.io/spring-framework/reference/data-access/jdbc.html)
- [JdbcTemplate operations](https://docs.spring.io/spring-framework/reference/data-access/jdbc/core.html)
- [Data access exception translation](https://docs.spring.io/spring-framework/reference/data-access/dao.html)
