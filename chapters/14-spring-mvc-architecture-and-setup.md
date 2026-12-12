# Chapter 14: Spring MVC Architecture and Setup

Spring Web MVC is the servlet-based web framework in Spring Framework. It receives HTTP requests through the Servlet API and routes them to application handlers. Understanding the request lifecycle helps you know where controllers, argument conversion, validation, views, and JSON responses fit.

## 1. Servlet-based web applications

A servlet container accepts HTTP connections and invokes servlet components. Spring MVC provides a central servlet named `DispatcherServlet`. It acts as a **front controller**: most application requests enter through this servlet, which delegates to Spring MVC infrastructure to find and invoke a handler.

The high-level path is:

```text
browser/client
  → servlet container
  → DispatcherServlet
  → handler mapping finds a controller method
  → handler adapter invokes it
  → return value handler selects a view or response body
  → HTTP response
```

Additional components can participate: argument resolvers create method arguments; message converters deserialize request bodies and serialize response bodies; exception resolvers translate failures; view resolvers locate server-rendered views.

## 2. Why a front controller helps

Without a shared entry point, each endpoint might separately implement request parsing, dispatch, error handling, and response writing. The front controller centralizes common web processing while allowing application handlers to stay focused on a specific operation.

The controller still needs to make correct decisions. Spring can bind a string to a number and invoke a method, but the application still must validate input, authorize actions, handle missing data, and choose a suitable response.

## 3. MVC can render views or return data

Spring MVC supports more than one presentation style:

- A **server-rendered web page** returns a logical view name with a model of values for the template.
- A **REST-style endpoint** returns data, commonly JSON, which a message converter serializes.

These are not separate HTTP protocols; both are handled by Spring MVC. The return value and annotations tell the framework whether to resolve a view or write a response body. Later chapters build both styles and show their differences.

## 4. Plain Framework setup in a servlet container

A plain Spring Framework MVC application needs compatible Spring MVC libraries and a Servlet container. The container hosts the application; Spring MVC handles the application request flow. One Java-based setup uses `AbstractAnnotationConfigDispatcherServletInitializer`:

```java
public class WebAppInitializer
        extends AbstractAnnotationConfigDispatcherServletInitializer {

    @Override
    protected Class<?>[] getRootConfigClasses() {
        return new Class<?>[] { RootConfiguration.class };
    }

    @Override
    protected Class<?>[] getServletConfigClasses() {
        return new Class<?>[] { WebConfiguration.class };
    }

    @Override
    protected String[] getServletMappings() {
        return new String[] { "/" };
    }
}
```

The root context commonly holds services and repositories. The servlet context can hold web-specific configuration and controllers. This parent/child arrangement is useful in traditional deployments, though a small application may use a simpler configuration. The mapping `/` sends application paths through the `DispatcherServlet`; static resource handling must be configured appropriately so assets are served.

An MVC configuration may enable the standard annotation-driven setup:

```java
@Configuration
@EnableWebMvc
@ComponentScan("example.library.web")
class WebConfiguration implements WebMvcConfigurer {
}
```

`@EnableWebMvc` imports MVC infrastructure for a plain Framework configuration. A `WebMvcConfigurer` lets the application customize selected features. Do not copy Boot-specific setup into a plain Framework project or vice versa; Boot usually configures a web server and MVC defaults for you.

## 5. Context relationship in a traditional deployment

In the initializer example, the root application context is the parent of a servlet-specific context. A child context can see beans from its parent; the parent should not depend on child-only web beans. This encourages a useful direction: web components use service components, while services do not depend on controllers.

```text
root context: services, repositories, shared infrastructure
      ↑ visible to
servlet context: controllers and web-specific infrastructure
```

For a small application, avoid introducing multiple contexts unless deployment or architecture requires them. More contexts add lifecycle and debugging complexity.

## 6. What `DispatcherServlet` coordinates

When a request arrives, the servlet asks a handler mapping which controller method matches. A handler adapter knows how to invoke that handler. Spring resolves method arguments from path variables, query parameters, headers, cookies, model attributes, or request bodies. The controller returns a result. A return value handler decides whether it is a view name, model, response body, or another supported result. A message converter can read or write formats such as JSON.

This infrastructure is why a method such as:

```java
@GetMapping("/books/{id}")
BookResponse find(@PathVariable long id) { ... }
```

can receive an ID from a URL and return an object that becomes JSON when configured as a response body. Chapter 15 covers route and parameter annotations precisely.

## 7. Spring MVC versus Spring WebFlux

Spring MVC is based on the Servlet API and is commonly used with imperative Java code. Spring WebFlux is the reactive web stack and has a different request-processing model. WebFlux can use a servlet container or a reactive server depending on configuration, but its core programming model centers on asynchronous/reactive streams.

Do not choose WebFlux only because it sounds faster. If most work uses blocking JDBC calls, a reactive stack does not make those calls non-blocking. Choose the model that matches the workload, team understanding, and dependencies. Chapter 22 compares the two in greater depth.

## 8. Static resources and path matching

Web applications often serve CSS, JavaScript, and images alongside controller endpoints. Configure static-resource paths deliberately and avoid mappings that shadow controllers. A catch-all controller route can accidentally intercept requests for assets. Place static content in the expected resource location and verify URLs in a browser or with an HTTP client.

Do not expose arbitrary filesystem paths as web resources. Map a controlled static directory or a dedicated file-storage service, enforce access policy, and treat uploaded content as untrusted.

## 9. Diagnosing setup problems

- **404 for every route:** verify the servlet mapping, controller package scan, and application context configuration.
- **Container fails to deploy:** check that the Servlet API/container version is compatible with the Spring release and the WAR packaging setup.
- **Service bean missing in controller context:** inspect parent/child context boundaries and scan roots.
- **JSON returned as a view name:** check whether the method is configured to return a response body and whether message conversion is configured.
- **Static files are intercepted:** inspect path mappings and static-resource handler configuration.
- **Boot and Framework setup are mixed:** identify which component starts the server and which configuration owns MVC infrastructure.

Read startup logs carefully; they often state whether mappings were registered and which servlet/context failed.

## Exercises with answers

### Exercise 1: identify the front controller

What is the main Spring MVC servlet that receives and coordinates requests?

**Answer:** `DispatcherServlet` is the front controller that coordinates request mapping, handler invocation, and response processing.

### Exercise 2: choose context direction

Should a service in the root context depend on a controller in the child servlet context?

**Answer:** No. The child can see parent beans, but the parent should not depend on child-only web beans. Keep service and repository layers independent of controllers.

### Exercise 3: view or JSON?

Which return style typically represents a server-rendered page: a logical view name plus model, or a response DTO marked for body conversion?

**Answer:** A logical view name plus a model is the typical server-rendered page style. A response DTO returned as a body is converted to a format such as JSON.

### Exercise 4: WebFlux decision

An application uses blocking JDBC calls for almost all work. Should the team assume WebFlux will make those calls non-blocking automatically?

**Answer:** No. Blocking calls remain blocking unless integrated through a suitable non-blocking strategy or isolated appropriately. Choose WebFlux for a reason and understand the end-to-end dependency model.

### Exercise 5: missing route

Controllers exist, but every route returns `404`. Name three setup checks.

**Answer:** Check the `DispatcherServlet` mapping, ensure controller packages are scanned in the servlet context, and confirm route annotations/method mappings. Also inspect startup logs for registered handler mappings.

## Challenge: trace and explain a request

For `GET /books/42`, describe how Spring MVC gets from the HTTP request to a JSON response. Name the responsibility of the container, servlet, mapping infrastructure, controller, and message converter.

### Worked solution

The servlet container accepts the connection and invokes the mapped `DispatcherServlet`. A handler mapping finds the controller method for `GET /books/{id}`. Spring resolves `42` into the method's ID argument and an adapter invokes it. The controller calls an application service and returns a response object. A return value handler recognizes that it is a body, and an HTTP message converter serializes the object as JSON. The servlet writes the status, headers, and body back to the client. Each step has a distinct responsibility that can be diagnosed separately.

## Key takeaways

- Spring MVC is the servlet-based web framework in Spring Framework.
- `DispatcherServlet` coordinates routing, invocation, and response handling as a front controller.
- MVC supports server-rendered views and data-oriented REST responses.
- Plain Framework setup needs servlet-container and MVC configuration; Boot automates much of that setup.
- Parent/child contexts should have clear visibility direction, with web code depending on services rather than the reverse.
- MVC and WebFlux have different programming models; choose intentionally.

## Further reading

- [Spring Web MVC reference](https://docs.spring.io/spring-framework/reference/web/webmvc.html)
- [DispatcherServlet](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet.html)
- [MVC configuration](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-config.html)
