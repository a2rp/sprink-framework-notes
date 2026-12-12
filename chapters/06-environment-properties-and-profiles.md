# Chapter 06: Environment, Properties, and Profiles

Applications often need values that change between a developer laptop, a test environment, and production: a database URL, a feature flag, a file limit, or a service endpoint. Keeping these values in source code makes the application harder to deploy and can expose secrets. Spring's Environment abstraction and configuration mechanisms help keep choices outside business logic.

## 1. Separate configuration from code

Avoid hard-coding environment-specific details in a service:

```java
final class BookService {
    private final String catalogHost = "http://localhost:8080";
}
```

That value works only in one environment. A better approach is to pass configuration into the component:

```java
final class CatalogClientSettings {
    private final URI baseUri;

    CatalogClientSettings(URI baseUri) {
        this.baseUri = baseUri;
    }

    URI baseUri() {
        return baseUri;
    }
}
```

Configuration should be read and validated near application startup, then passed into the parts that need it. This makes settings visible and allows a test to supply a harmless local value.

## 2. The Environment abstraction

Spring's `Environment` represents profiles and property sources available to the application. A property source can be a properties file, system property, environment variable, or another supported source. The exact set of sources and precedence depends on the application and its bootstrap setup; avoid guessing which value wins when multiple sources define the same key.

With Java configuration, an `Environment` can be injected to inspect a setting:

```java
@Configuration
class StorageConfiguration {
    @Bean
    CatalogClientSettings catalogClientSettings(Environment environment) {
        String baseUrl = environment.getRequiredProperty("catalog.base-url");
        return new CatalogClientSettings(URI.create(baseUrl));
    }
}
```

Using a required lookup makes missing configuration fail clearly during startup. If a value has a safe default, express that default intentionally; do not default credentials or security controls to unsafe values.

## 3. Property placeholders and `@Value`

`@Value` can inject a property into a bean:

```java
@Component
class UploadPolicy {
    private final long maxBytes;

    UploadPolicy(@Value("${uploads.max-bytes}") long maxBytes) {
        this.maxBytes = maxBytes;
    }

    boolean accepts(long size) {
        return size >= 0 && size <= maxBytes;
    }
}
```

The placeholder `${uploads.max-bytes}` is resolved from the configured property sources. Constructor injection keeps the value explicit and allows a direct unit test. A default can be written in a placeholder where appropriate, but defaults should be deliberate and documented.

For many related settings, a dedicated immutable configuration object is clearer than injecting many individual strings throughout the application. Validate the values once, near configuration creation, rather than discovering an invalid URL halfway through a request.

## 4. Loading a properties file

A plain Spring application can use a properties resource and register it as a property source:

```properties
catalog.base-url=https://catalog.example.test
uploads.max-bytes=5242880
```

```java
@Configuration
@PropertySource("classpath:catalog.properties")
class CatalogConfiguration {
    @Bean
    CatalogClientSettings catalogClientSettings(Environment environment) {
        URI uri = URI.create(environment.getRequiredProperty("catalog.base-url"));
        return new CatalogClientSettings(uri);
    }
}
```

The resource should be on the classpath. Check that it is packaged and that its path and spelling match. A missing required property should produce a startup failure that points to configuration rather than a mysterious null value later.

Do not commit real passwords, access tokens, or private keys into a properties file. Use the deployment platform's secret mechanism or an appropriate external secret store. A sample file can show key names and harmless local defaults without containing real credentials.

## 5. Profiles select environment-specific configuration

A **profile** is a named set of bean definitions that should be active for a particular environment. For example, a local development profile might use an in-memory repository, while a production profile uses a database-backed one.

```java
@Configuration
@Profile("development")
class DevelopmentStorageConfiguration {
    @Bean
    BookRepository bookRepository() {
        return new InMemoryBookRepository();
    }
}

@Configuration
@Profile("production")
class ProductionStorageConfiguration {
    @Bean
    BookRepository bookRepository(DataSource dataSource) {
        return new JdbcBookRepository(dataSource);
    }
}
```

The application must activate the intended profile. In a test, it may be activated through test configuration; in a deployed application, the environment or launch configuration selects it. If no profile is active, unprofiled configuration is generally available. Check the exact framework version's profile documentation if combining profiles or using expressions.

Profiles should select infrastructure and environment-specific wiring, not become a substitute for feature-level authorization. A production profile does not prove that a user is allowed to perform an action.

## 6. Keep configuration safe and explainable

Good configuration practice:

- give each key a clear name and expected type;
- fail early for required missing values;
- validate URLs, ranges, and file paths before the app serves traffic;
- use harmless defaults only when they are truly safe;
- keep secrets out of source control and logs;
- document which environment supplies each required key;
- make tests set their own values instead of depending on a developer machine.

Do not log an entire configuration object if it may contain secrets. Redact credentials and tokens even from debug output. If a startup failure names a missing property, report the key and environment requirement without printing the secret's value.

## 7. Testing with properties and profiles

A direct unit test can pass configuration through a constructor:

```java
@Test
void rejectsAnUploadLargerThanTheLimit() {
    UploadPolicy policy = new UploadPolicy(100);
    assertFalse(policy.accepts(101));
}
```

A context test can verify that a particular profile selects the expected bean. This checks framework configuration, not only business behavior. Avoid requiring production credentials in a unit test. Use test-specific values and mock or replace external infrastructure only at the boundary being tested.

When a configuration test fails, inspect the active profile, registered property sources, missing keys, type conversion, and duplicate bean definitions. Print only safe diagnostics.

## 8. Common mistakes

- **Property key typo:** a placeholder names `catalog.base-url` but the file says `catalog.baseUrl`. Keep names consistent and test context startup.
- **Wrong resource path:** a classpath resource is not found because it is outside the resources directory or the path is wrong.
- **No active profile:** a profile-specific bean is absent. Verify which profile is active and whether the expected default should be unprofiled.
- **Duplicate implementations:** two profiles or an unprofiled bean create multiple candidates. Ensure environment selections are mutually appropriate.
- **Secret committed accidentally:** remove it from source, rotate/revoke it, and consider repository history exposure. Merely deleting it in a later commit does not make an exposed credential safe.
- **Configuration scattered everywhere:** many components read raw environment keys independently. Centralize related values and validate them once.

## Exercises with answers

### Exercise 1: identify a hard-coded setting

An API client class contains a production URL as a string constant. What is one benefit of moving the URL into configuration?

**Answer:** The same application build can target different environments without changing source code. Tests can also provide a local URL, and startup can validate the value before a request uses it.

### Exercise 2: required property

The application cannot work without `catalog.base-url`. Should a missing value silently become an empty string?

**Answer:** No. An empty URL is not a safe fallback. Require the property and fail at startup with a clear message so the deployment can be corrected.

### Exercise 3: select an implementation

Which concern is a reasonable use of profiles: choosing in-memory versus JDBC storage, or deciding whether a logged-in user may delete a book?

**Answer:** Choosing environment-specific storage is a reasonable profile concern. User authorization should be enforced for the request and identity; an environment profile is not an access-control rule.

### Exercise 4: secret handling

A real database password was committed to a public repository and then removed in a new commit. Is it safe to keep using the password?

**Answer:** No. Assume it was exposed. Rotate or revoke the credential, remove it from current configuration, review access, and use a secret-management mechanism. A deletion commit does not erase copies or history.

### Exercise 5: configuration test failure

A test cannot find a `BookRepository` that exists in a `production` configuration. Name two checks.

**Answer:** Confirm that the `production` profile is active in the test and confirm that the production configuration class is loaded or scanned. Also check for a typo in the profile name and mutually exclusive configuration conditions.

## Challenge: validate environment-specific settings

Create a `CatalogClientSettings` class requiring a base URL and request timeout. Reject a non-HTTP(S) URL and a non-positive timeout. Supply harmless development and test values through configuration, and ensure no secret is included in logs.

### Worked solution sketch

Keep the values immutable and validate them at construction:

```java
final class CatalogClientSettings {
    private final URI baseUri;
    private final Duration timeout;

    CatalogClientSettings(URI baseUri, Duration timeout) {
        String scheme = baseUri.getScheme();
        if (!"http".equalsIgnoreCase(scheme) && !"https".equalsIgnoreCase(scheme)) {
            throw new IllegalArgumentException("Catalog URL must use HTTP or HTTPS");
        }
        if (timeout.isZero() || timeout.isNegative()) {
            throw new IllegalArgumentException("Timeout must be positive");
        }
        this.baseUri = baseUri;
        this.timeout = timeout;
    }
}
```

Read the values in a configuration class and create this object once. A development properties file can point to a local test server, while production values arrive from the deployment environment. Log that the settings loaded, but do not print credentials or sensitive query strings.

## Key takeaways

- Keep environment-specific settings outside business logic and pass them through clear configuration objects.
- The Environment abstraction reads profiles and values from property sources.
- Required configuration should fail early; unsafe secrets should never be committed.
- Profiles are useful for environment-specific bean wiring, not for user authorization.
- Test profile selection and property binding explicitly when they are important to application startup.

## Further reading

- [Environment abstraction](https://docs.spring.io/spring-framework/reference/core/beans/environment.html)
- [Using `@PropertySource`](https://docs.spring.io/spring-framework/reference/core/beans/environment.html#beans-using-propertysource)
- [Bean definition profiles](https://docs.spring.io/spring-framework/reference/core/beans/environment.html#beans-definition-profiles)
