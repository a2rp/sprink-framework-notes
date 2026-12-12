# Chapter 17: Form Handling, Validation, and View Models

Spring MVC can bind form parameters to a Java object, validate that object, and pass values to a server-rendered view. Form handling is a boundary: every field is client-controlled, even when the browser displays a trusted-looking page. Use a purpose-built form object, validate on the server, and keep persistence entities out of direct binding.

## 1. Build a form view model

A **view model** carries values needed to render a page. A form-backing object represents the fields the user may submit. It is not necessarily the domain entity or database object.

```java
public class BookForm {
    @NotBlank
    @Size(max = 160)
    private String title;

    @NotBlank
    @Size(max = 120)
    private String author;

    public String getTitle() { return title; }
    public void setTitle(String title) { this.title = title; }
    public String getAuthor() { return author; }
    public void setAuthor(String author) { this.author = author; }
}
```

The class contains only fields the user is allowed to provide. Internal ID, owner identity, approval status, and audit fields should be set by trusted application code.

## 2. Render a form with `Model`

```java
@Controller
@RequestMapping("/books")
class BookPageController {
    private final CatalogService catalog;

    BookPageController(CatalogService catalog) {
        this.catalog = catalog;
    }

    @GetMapping("/new")
    String newForm(Model model) {
        model.addAttribute("form", new BookForm());
        return "books/new";
    }
}
```

The `Model` carries attributes to the view. The logical name `books/new` is resolved by the configured template engine or view resolver. The template binds form controls to properties of the `form` object and displays field errors accessibly.

## 3. Bind and validate a form submission

```java
@PostMapping
String create(@Valid @ModelAttribute("form") BookForm form,
              BindingResult errors,
              RedirectAttributes redirectAttributes) {
    if (errors.hasErrors()) {
        return "books/new";
    }

    long id = catalog.create(form.getTitle(), form.getAuthor());
    redirectAttributes.addFlashAttribute("notice", "Book created.");
    return "redirect:/books/" + id;
}
```

`@ModelAttribute` binds request parameters to the form object. `@Valid` triggers validation. `BindingResult` must immediately follow the validated parameter so the method can inspect its errors. On invalid input, return the form view so values and error messages can be rendered. On valid input, call the service; do not create a persistence entity directly from every submitted field.

## 4. Post/Redirect/Get

After a successful form POST, redirect to a GET page. This is the **Post/Redirect/Get** pattern. It reduces accidental duplicate submission when a user refreshes the resulting page and gives the browser a clean URL to bookmark.

`RedirectAttributes.addFlashAttribute` stores a temporary message for the redirected request. Flash attributes are not the same as permanent session state. Use them for a short success notice, not for large objects or sensitive information.

If a user refreshes before the redirect completes or retries a request after a network failure, duplicate writes can still happen. Important create operations may require an idempotency strategy beyond Post/Redirect/Get.

## 5. Display validation errors safely

The template should identify which field failed and provide a specific correction. Use accessible labels, associate errors with controls, and do not rely on color alone. Escape user-supplied values when rendering HTML; modern template engines commonly escape by default, but avoid unescaped-output features for untrusted content.

There are two broad classes of errors:

- binding/conversion error: submitted text cannot become the target type;
- validation error: a typed value violates a rule.

For example, `pages=abc` cannot become an integer, while `pages=-1` is an integer but may violate a minimum. Keep messages clear and avoid returning stack traces or raw exception messages to the page.

## 6. Restrict fields with `WebDataBinder`

A form object is the primary defense against over-posting. You can also restrict binder fields:

```java
@InitBinder("form")
void configureForm(WebDataBinder binder) {
    binder.setAllowedFields("title", "author");
}
```

This allows only named form properties to be bound. Confirm the attribute name and exact field names match the controller and template. Test unexpected fields rather than assuming they are ignored safely. Binding restrictions do not replace authorization or service-level ownership checks.

## 7. Populate reference data for a form

A form may need a list of categories. Add those choices to the model from a service:

```java
@ModelAttribute("categories")
List<CategoryOption> categories() {
    return categoryService.availableOptions();
}
```

Or add them in the form handler. Do not trust the submitted category label; bind a stable ID and have the service verify that the selected category exists and the current user may use it. The model list helps render a form but does not guarantee the request selected a valid option.

## 8. Session attributes and multi-step forms

`@SessionAttributes` can keep selected model attributes across several requests. This can support a multi-step wizard, but session state has lifecycle, concurrency, and cleanup concerns. Users may open multiple tabs or abandon a flow. Keep only the minimal temporary data in session, validate it again before final submission, and clear it when the workflow completes.

For longer or more complex workflows, a persisted draft or explicit workflow object may be easier to recover and audit than an implicit session attribute.

## 9. File inputs

Spring MVC can bind multipart uploads to a `MultipartFile` when multipart support is configured:

```java
@PostMapping("/cover")
String uploadCover(@RequestParam("file") MultipartFile file) {
    if (file.isEmpty()) {
        throw new IllegalArgumentException("Choose a file");
    }
    // Validate type/size and store using a generated server-side name.
    return "redirect:/books";
}
```

Never trust the browser-provided filename or MIME type as proof of safety. Enforce size limits, allowlist formats, inspect content when appropriate, generate a storage name, store outside executable web roots, and apply access control to downloads. Do not load arbitrarily large uploads fully into memory. A real upload workflow also needs cleanup and malware/security policy appropriate to the application.

## 10. Test the form workflow

An MVC test should verify both the invalid and valid paths:

- GET `/books/new` provides the form and reference data;
- invalid POST returns the form with field errors and does not call the create service;
- valid POST calls the service with approved values and redirects;
- forged internal fields cannot change protected state;
- flash notice appears on the next page when configured.

Keep a separate service test for business rules. A controller test should not be the only protection for a rule that another caller can bypass.

## Common mistakes

- binding directly to a JPA entity;
- placing `BindingResult` away from the validated argument;
- returning a success view after validation fails;
- trusting a hidden field for owner or role;
- re-rendering without restoring required reference data;
- storing large or sensitive form state in a session;
- trusting uploaded filename, extension, or client MIME type;
- sending a success response before the service operation completes.

## Exercises with answers

### Exercise 1: choose a form type

Your `Book` entity has `id`, `title`, `ownerId`, and `isFeatured`. A user can choose only the title. What should the form object contain?

**Answer:** Only the allowed title field. The service should set identity and featured status from trusted server-side rules.

### Exercise 2: `BindingResult` placement

Where should `BindingResult` appear in a method signature with `@Valid @ModelAttribute BookForm form`?

**Answer:** Immediately after the validated form parameter, so Spring associates the result with that object's binding and validation errors.

### Exercise 3: Post/Redirect/Get

Why redirect after a successful form POST?

**Answer:** It moves the browser to a GET URL and reduces duplicate submission on refresh. It does not guarantee idempotency against retries or network failures.

### Exercise 4: forged hidden input

A hidden field contains `ownerId=12`. Can the server trust it because the browser did not display it?

**Answer:** No. A client can edit any submitted value. Determine ownership from authenticated server-side identity and enforce it in the service.

### Exercise 5: upload filename

Why should a server generate its own storage name rather than using `MultipartFile.getOriginalFilename()` as a filesystem path?

**Answer:** The filename is untrusted and may contain path traversal or collisions. Generate a safe storage key, validate the content, and keep storage outside an executable web root.

## Challenge: secure a book form

Design GET and POST handlers for a create-book form with title, author, and category ID. Include validation, binding restrictions, invalid response behavior, and the successful redirect. Explain how the service verifies the category.

### Worked solution sketch

The GET handler adds a fresh `BookForm` and a server-generated category option list. The POST handler receives a validated form and adjacent `BindingResult`; if invalid, it reloads category options and returns the same view. The binder allows only title, author, and category ID. On valid input, the controller delegates to a service, which checks that the category exists and is selectable for the current user before creating the book. The controller redirects to the created book's GET page and may set a short flash notice. A test submits an extra `ownerId` parameter and verifies it cannot alter ownership.

## Key takeaways

- Form DTOs are view/input models; they should not be persistence entities.
- Bind, validate, then delegate to a service; keep ownership and business rules server-side.
- Post/Redirect/Get improves browser behavior but does not replace idempotency.
- Use binder allowlists as defense in depth and test forged fields.
- Treat session values and uploaded files as untrusted, temporary input requiring lifecycle and security design.

## Further reading

- [Spring MVC model attributes](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-methods/modelattrib-method-args.html)
- [Spring MVC data binding](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-data-binding.html)
- [Multipart resolver](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet/multipart.html)
