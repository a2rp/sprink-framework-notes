# Chapter 07: Resources, Events, and Internationalization

Spring's application context offers useful services beyond bean creation. It can help locate resources, publish application events, and resolve messages for different locales. These features are small pieces of infrastructure; use them when they make a boundary clearer, not as a replacement for ordinary method calls.

## 1. Why resource loading needs an abstraction

A file can come from a classpath directory, a JAR, a filesystem path, or a URL. Code that assumes every resource is a `File` may work in a developer checkout and fail after packaging because a resource inside a JAR is not necessarily a normal filesystem file.

Spring's `Resource` abstraction represents a resource without forcing every caller to know exactly how it is stored. A `ResourceLoader` can resolve a location into a resource.

```java
@Component
class CatalogTextLoader {
    private final ResourceLoader resourceLoader;

    CatalogTextLoader(ResourceLoader resourceLoader) {
        this.resourceLoader = resourceLoader;
    }

    String load() throws IOException {
        Resource resource = resourceLoader.getResource("classpath:catalog-intro.txt");
        try (InputStream input = resource.getInputStream()) {
            return new String(input.readAllBytes(), StandardCharsets.UTF_8);
        }
    }
}
```

The `classpath:` prefix asks for a resource on the application's classpath, commonly placed in `src/main/resources`. Other prefixes and default rules depend on the loader and application. Handle streams with try-with-resources. Do not turn user-supplied paths directly into filesystem resource locations without validating the path; that can create path traversal vulnerabilities.

## 2. Resource patterns

Use a resource location that describes where the data belongs:

```text
classpath:templates/welcome.txt
file:/var/app/imports/books.csv
https://example.test/catalog.json
```

Whether remote URL resources are available and how they are opened depends on the loader. Remote resource access introduces network timeouts, trust, and availability concerns. For a teaching example, prefer a classpath resource. For uploaded or user-managed files, use a carefully designed storage service instead of pretending they are packaged application resources.

`Resource` can also expose metadata such as whether the resource exists or can be read. The exact method behavior depends on the resource type. A resource may be readable without being a `File`; prefer its stream or input-source abstraction when portability matters.

## 3. Events communicate facts inside an application

An event is a statement that something happened, such as `BookRegistered`. A publisher can publish it without directly calling every listener. Listeners subscribe to the event type.

```java
public record BookRegistered(String title) {}

@Service
class CatalogService {
    private final ApplicationEventPublisher publisher;

    CatalogService(ApplicationEventPublisher publisher) {
        this.publisher = publisher;
    }

    void register(String title) {
        // Save and validate the book first in a real application.
        publisher.publishEvent(new BookRegistered(title));
    }
}

@Component
class CatalogAuditListener {
    @EventListener
    void recordRegistration(BookRegistered event) {
        System.out.println("Registered: " + event.title());
    }
}
```

In supported Java versions, a record is a concise immutable data carrier. If the project's Java baseline does not support records, use a normal immutable class instead. Spring also supports ordinary event objects; the key idea is that the event carries a fact, while a listener reacts to it.

## 4. Events versus direct method calls

Events are useful when a completed action has independent reactions, such as recording audit information and updating an in-process search index. They can reduce direct coupling between the publisher and listeners.

Events are not automatically a message broker or a durable queue. In a common synchronous setup, listeners may run in the publishing call path. A listener exception can therefore affect the operation that published the event. If the application needs durable delivery across process restarts, independent scaling, or cross-service communication, use a persistent messaging design rather than assuming an in-memory Spring event provides those guarantees.

Use a direct method call when one component requires another component's result or when the sequence is part of one clear workflow. If the code publishes many events with unclear names, event flow becomes harder to trace than ordinary calls.

## 5. Event timing and transaction considerations

Ask when listeners should react. Should an audit record be written before a database change, after it commits, or even if the change rolls back? The answer changes correctness. A plain application event does not by itself guarantee that an external effect is coordinated with a database commit. Later transaction and messaging designs address these concerns.

If listener work is slow, moving it to another thread changes error handling, ordering, and visibility of transaction state. Do not add asynchronous event processing until you understand what can be lost, what can be retried, and how failures are monitored.

## 6. Message resolution and localization

An application may need user-facing text in more than one language. A message source resolves a key using a locale, with a default message bundle as a fallback.

Example properties files:

```properties
# messages.properties
catalog.book-created=Book created successfully.
catalog.missing=Book was not found.
```

```properties
# messages_fr.properties
catalog.book-created=Livre créé avec succès.
catalog.missing=Livre introuvable.
```

A message source can be configured with a `ResourceBundleMessageSource` in plain Spring configuration:

```java
@Bean
MessageSource messageSource() {
    ResourceBundleMessageSource source = new ResourceBundleMessageSource();
    source.setBasename("messages");
    source.setDefaultEncoding("UTF-8");
    return source;
}
```

Then resolve a key:

```java
String text = messageSource.getMessage(
        "catalog.book-created", null, Locale.FRENCH);
```

If a message contains parameters, supply arguments:

```properties
catalog.greeting=Hello, {0}!
```

```java
String greeting = messageSource.getMessage(
        "catalog.greeting", new Object[] { "Mina" }, Locale.ENGLISH);
```

Do not build translated sentences by joining fragments. Word order and grammar differ between languages. Put a complete sentence in each locale bundle and pass values as parameters.

## 7. Locale selection is a boundary decision

The locale can come from an HTTP request, a user preference, or an explicit application setting. A command-line job may use a configured locale; a web application may resolve a locale per request. Keep locale selection at the boundary and pass it to the message-rendering operation where appropriate.

Do not trust arbitrary locale strings to select arbitrary files. Use supported locale resolution and a controlled set of message bundles. If a key is missing, define the desired fallback behavior and test it.

## 8. Testing resource, event, and message behavior

For a resource loader, test both successful loading and a missing-resource case. Keep test resources under `src/test/resources` and use known small files. For an event listener, a focused test can call the listener directly; a context test can verify publication wiring. For localization, test representative keys in the default locale and another supported locale, and check fallback behavior.

Avoid assertions that depend only on printed output when the behavior can be represented more directly. A listener can call an `AuditWriter` interface; a fake writer can record which event it received. That keeps the test deterministic and focused.

## Exercises with answers

### Exercise 1: classpath resource

Why can converting every Spring resource to `File` fail after packaging an application as a JAR?

**Answer:** A classpath resource inside a JAR is not necessarily an ordinary filesystem file. Reading through the resource's stream works across more resource types.

### Exercise 2: event guarantee

Does publishing a Spring application event guarantee that an event is durably stored and delivered after a process crash?

**Answer:** No. A normal in-process application event is not automatically a durable broker. Use persistent messaging or another durable design if delivery across crashes is required.

### Exercise 3: method call or event

`CatalogService` needs the result from `PricingService` before it can calculate a quote. Should it use an event or a direct call?

**Answer:** A direct method call is clearer because the service needs a result to continue the same workflow. Events are better for independent reactions to a fact that has occurred.

### Exercise 4: localization

Why is it risky to create a localized sentence by concatenating “Book” + “created” + “successfully” from separate keys?

**Answer:** Languages have different grammar and word order. Store a complete message per locale and use placeholders for values.

### Exercise 5: event timing

An event listener sends an external email immediately after a service publishes `BookRegistered`, but the database transaction later rolls back. What inconsistency can occur?

**Answer:** The email can claim a book was registered even though the database change did not commit. Decide whether the reaction should occur after commit or use a durable coordination pattern such as an outbox when reliable delivery matters.

## Challenge: publish a localized registration message

After a service registers a book, publish an event. A listener should resolve a localized message using a supplied locale and pass the final text to a `NotificationSender`. Add English and French message bundles and a test using a fake sender.

### Worked solution sketch

Keep the event as immutable data, resolve the message through `MessageSource`, and send through an interface:

```java
@Component
class RegistrationListener {
    private final MessageSource messages;
    private final NotificationSender sender;

    RegistrationListener(MessageSource messages, NotificationSender sender) {
        this.messages = messages;
        this.sender = sender;
    }

    @EventListener
    void onBookRegistered(BookRegistered event) {
        String text = messages.getMessage("catalog.book-created", null,
                event.locale());
        sender.send(event.destination(), text);
    }
}
```

The event should contain only data needed by the listener, such as destination and locale, or the listener can receive locale through a separate well-defined request context. A fake sender in the test records the message; asserting the resolved text verifies localization without sending a real email. In a real system, consider transaction timing and durable delivery before sending external effects from an in-process listener.

## Key takeaways

- Spring's resource abstraction helps read data without assuming it is always a filesystem file.
- Application events describe facts and support decoupled in-process reactions, but are not automatically durable messaging.
- Use direct calls when a caller needs a result or a strict sequence.
- Message sources resolve complete localized messages by key and locale.
- Locale and resource paths are inputs that need controlled, safe handling.
- Test side effects through narrow interfaces and fakes rather than relying only on logs.

## Further reading

- [Resources](https://docs.spring.io/spring-framework/reference/core/resources.html)
- [Application events and listeners](https://docs.spring.io/spring-framework/reference/core/beans/context-introduction.html#context-functionality-events)
- [Internationalization using `MessageSource`](https://docs.spring.io/spring-framework/reference/core/beans/context-introduction.html#context-functionality-messagesource)
