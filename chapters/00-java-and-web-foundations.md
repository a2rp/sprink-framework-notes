# Chapter 00: Java and Web Foundations

Spring is a Java framework, so it helps to understand the shapes of Java programs and web requests before learning framework annotations. You do not need to master all of Java first. This chapter gives you the minimum vocabulary used throughout the notes and a small exercise project to practice it.

## 1. Java source, classes, and objects

Java source code is written in `.java` files. The compiler turns it into bytecode, which a Java Virtual Machine (JVM) can run. A **class** describes a kind of object; an **object** is one instance created from that class.

```java
public class Book {
    private final String title;

    public Book(String title) {
        this.title = title;
    }

    public String title() {
        return title;
    }
}
```

`Book` is a class. Its constructor receives the initial title. `new Book("Dune")` creates an object. The `private` field keeps the object's internal state from being changed directly by unrelated code. `final` means the reference is assigned once during construction.

```java
Book first = new Book("Dune");
System.out.println(first.title());
```

The output is `Dune`. The variable `first` refers to the object. Java types help the compiler catch mistakes: a `Book` variable cannot normally be assigned a `String`.

## 2. Methods, parameters, and return values

A method is a named unit of work. Parameters carry input into it; a return value carries a result out.

```java
public int remainingPages(int totalPages, int pagesRead) {
    return totalPages - pagesRead;
}
```

`int` before the method name is its return type. Both parameters are integers. Calling `remainingPages(320, 80)` returns `240`. A method with `void` as its return type does not return a value:

```java
public void printTitle(Book book) {
    System.out.println(book.title());
}
```

Small methods with clear names are easier to test and easier for another person to understand. Later, Spring will manage objects whose methods implement these responsibilities.

## 3. Interfaces and implementations

An interface describes behavior without requiring callers to know the implementation details.

```java
public interface BookCatalog {
    Book findByTitle(String title);
}

public class InMemoryBookCatalog implements BookCatalog {
    @Override
    public Book findByTitle(String title) {
        if ("Dune".equalsIgnoreCase(title)) {
            return new Book("Dune");
        }
        return null;
    }
}
```

The interface says what a catalog can do. The class supplies one way to do it. Another implementation could read from a database. A service can depend on `BookCatalog` instead of being tightly coupled to a particular storage class. This is one of the design ideas that makes dependency injection useful.

In production code, avoid returning `null` where absence is expected; `Optional<Book>` or a domain-specific result can express that case more clearly. We keep this first example small so the interface idea is visible.

## 4. Packages and imports

Packages group related classes and create qualified names. A class at the top of a Java file may declare its package:

```java
package example.library;

import java.util.List;

public class CatalogService {
    private final List<Book> books;

    public CatalogService(List<Book> books) {
        this.books = books;
    }
}
```

The directory structure normally matches the package: `example/library/CatalogService.java` beneath the source root. `import` lets you use a type's shorter name instead of its full package-qualified name. Spring's component scanning later relies on package boundaries, so keeping application classes in a sensible package tree matters.

## 5. Collections, generics, and exceptions

Collections hold groups of values. Generics tell the compiler what kind of values a collection contains.

```java
List<Book> books = new ArrayList<>();
books.add(new Book("Dune"));
books.add(new Book("Kindred"));

for (Book book : books) {
    System.out.println(book.title());
}
```

`List<Book>` is a list that should contain `Book` objects. Generics help prevent accidental mixing of unrelated types.

An exception represents an unusual condition or failure. Java distinguishes checked exceptions from unchecked runtime exceptions, but either way a caller should handle a failure only when it can take a meaningful action. Do not silently catch an exception and pretend an operation succeeded.

```java
try {
    String text = Files.readString(Path.of("books.txt"));
    System.out.println(text);
} catch (IOException exception) {
    System.err.println("Could not read the books file.");
}
```

The message shown to a user can be simple; logs or diagnostic output for developers should retain enough context to investigate. Later chapters show how Spring applications report errors at web boundaries.

## 6. Build tools and dependencies

A Java project usually has a build tool. Maven or Gradle can compile source, run tests, package the application, and download declared libraries called **dependencies**. Build files also describe project identity and build rules.

A dependency is not just a file copied into a folder. It has a version and may rely on other dependencies. Keep versions aligned using the project's chosen dependency-management approach. When a tutorial says “add Spring Context,” verify the coordinates and version against the exact Spring release you selected.

The typical source layout is:

```text
src/main/java/       application source
src/main/resources/  configuration and resource files
src/test/java/       test source
```

Tests should be repeatable: the same code and inputs should produce the same result. Avoid relying on a database, file, or network service that may not exist on another learner's computer unless the test explicitly sets that dependency up.

## 7. Web basics: request and response

HTTP is a request-and-response protocol. A client sends a request to a server; the server returns a response. A request usually has a method, path, headers, and sometimes a body.

```text
GET /books/7 HTTP/1.1
Host: localhost:8080
Accept: application/json
```

The method describes the kind of operation being requested. `GET` normally reads; `POST` commonly creates or submits; `PUT` commonly replaces; `PATCH` commonly changes part; `DELETE` commonly removes. The path identifies a resource or operation. Headers carry metadata, such as the expected response format. A body carries data for methods that need it.

A response includes a status code, headers, and sometimes a body:

```text
HTTP/1.1 200 OK
Content-Type: application/json

{"id":7,"title":"Dune"}
```

The `200` status indicates success for this example. Common categories are `2xx` success, `4xx` client-side request problems, and `5xx` server-side failures. The exact status should match the API contract. A missing book may result in `404`; invalid input may result in `400`; an unexpected application failure may result in `500`.

## 8. JSON and data formats

JSON represents objects, arrays, strings, numbers, booleans, and `null`:

```json
{
  "title": "Dune",
  "authors": ["Frank Herbert"],
  "publishedYear": 1965,
  "available": true
}
```

JSON property names are strings. An API's JSON is a public contract: renaming a field may break clients. Later, Spring MVC's message converters map Java objects to and from formats such as JSON.

## 9. A small Java exercise before Spring

Create an interface `BookRepository` with a method `List<Book> findAll()`. Create a class `InMemoryBookRepository` that stores a list supplied through its constructor and returns it from `findAll()`. Then create a `CatalogService` that receives a `BookRepository` in its constructor and has a method that returns the number of books.

The important design decision is that `CatalogService` receives its collaborator instead of creating `new InMemoryBookRepository()` inside itself. That keeps the service independent of where books are stored and makes it easy to pass a fake repository in a test. Spring can later perform this wiring for the application.

## Exercises (try first, then compare)

### Exercise 1: identify Java parts

In `public int total(int a, int b)`, what is the return type, method name, and how many parameters are there?

**Answer:** The return type is `int`, the method name is `total`, and there are two parameters: `a` and `b`.

### Exercise 2: interface or implementation?

You want a service to work with either an in-memory catalog or a database-backed catalog. Which should the service depend on: the interface or the concrete in-memory class?

**Answer:** Depend on the interface. The concrete in-memory class is one implementation. A database-backed class can implement the same interface, allowing the service to keep its behavior while storage changes.

### Exercise 3: read the request

For `GET /books/7`, name the HTTP method and path. Would you normally expect a request body for this read?

**Answer:** The method is `GET` and the path is `/books/7`. A simple read usually does not need a request body; the path identifies the book.

### Exercise 4: choose a likely status

An API receives malformed JSON for a create request. Is `200`, `400`, or `500` the most appropriate broad category?

**Answer:** `400` is the most appropriate category because the client supplied an invalid request. The API should return a useful validation or parsing message without exposing internal stack traces.

### Exercise 5: collections

What does `List<Book>` communicate to the compiler and reader?

**Answer:** It communicates that this list is intended to contain `Book` values. Generics let the compiler check uses of the collection and help prevent unrelated values from being added.

## Challenge: build a tiny catalog without Spring

Implement `Book`, a `BookRepository` interface, an in-memory repository, and a service that can list all books and count them. Construct these objects in a small `main` method. Then create a second repository implementation that returns a different list and pass it to the same service.

### Worked solution sketch

```java
import java.util.List;

final class Book {
    private final String title;

    Book(String title) {
        this.title = title;
    }

    String title() {
        return title;
    }
}

interface BookRepository {
    List<Book> findAll();
}

final class InMemoryBookRepository implements BookRepository {
    private final List<Book> books;

    InMemoryBookRepository(List<Book> books) {
        this.books = List.copyOf(books);
    }

    @Override
    public List<Book> findAll() {
        return books;
    }
}

final class CatalogService {
    private final BookRepository repository;

    CatalogService(BookRepository repository) {
        this.repository = repository;
    }

    List<Book> allBooks() {
        return repository.findAll();
    }

    int count() {
        return repository.findAll().size();
    }
}
```

Create the graph explicitly in `main`:

```java
BookRepository repository = new InMemoryBookRepository(
        List.of(new Book("Dune"), new Book("Kindred")));
CatalogService service = new CatalogService(repository);
System.out.println(service.count()); // 2
```

The service does not know how the repository stores data. This is the key idea to bring into the next chapters: Spring does not remove ordinary Java design; it helps assemble ordinary objects and their collaborators.

## Key ideas to remember

- A class defines a type; an object is a runtime instance.
- Interfaces describe capabilities, while classes implement them.
- Constructor parameters make required dependencies explicit.
- Build tools compile, test, package, and resolve project dependencies.
- HTTP clients send requests; servers return status codes, headers, and optional bodies.
- JSON is a data format, while an API defines the meaning and stability of its fields.
- The simplest Spring learning examples are still Java applications with explicit object responsibilities.

## Further reading

- [Dev.java learning paths](https://dev.java/learn/) - official Java language and platform learning material.
- [MDN: An overview of HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview) - an accessible guide to requests, responses, and web communication.
- [Apache Maven guides](https://maven.apache.org/guides/) - official guides for Maven project and build fundamentals.

