# Chapter 10: Validation, Data Binding, and Formatting

Applications receive text and structured values from forms, HTTP requests, files, and configuration. Before using that data, an application must convert it into types and check that it satisfies rules. Spring offers data binding and validation support, and it integrates with Bean Validation implementations. This chapter explains the boundary between conversion and validation and shows how to avoid binding fields a caller should not control.

## 1. Conversion is not validation

Converting the string `"42"` to an integer answers: “Can this text be represented as an integer?” Validation answers: “Is 42 allowed for this application operation?”

For example, `"-2"` may convert to an integer but still be invalid as a page count. A date may parse correctly but fall outside an allowed reservation window. Keep these responsibilities separate:

```text
external text → conversion → typed input → validation → application operation
```

Validation should report useful, field-level problems. It should not be the only protection for important invariants: business rules must also be enforced in the service/domain boundary, and persistence constraints can provide a final integrity guarantee.

## 2. Bean Validation annotations

Spring can integrate with a Bean Validation provider. A request or form object can declare common constraints:

```java
public class CreateBookForm {
    @NotBlank
    @Size(max = 160)
    private String title;

    @Min(1)
    @Max(3000)
    private int pageCount;

    public String getTitle() { return title; }
    public void setTitle(String title) { this.title = title; }
    public int getPageCount() { return pageCount; }
    public void setPageCount(int pageCount) { this.pageCount = pageCount; }
}
```

`@NotBlank` rejects `null`, empty, and whitespace-only text. `@Size` limits length. `@Min` and `@Max` define numeric bounds. The validation API package namespace depends on the compatible platform and Framework version; use the Jakarta or legacy validation API that your selected stack requires rather than mixing them.

A constraint annotation expresses an input-level rule. For example, the title must be present and short enough for this request. A rule like “a book cannot be borrowed twice at the same time” requires looking at application state and belongs in the service/domain layer, often backed by a database constraint or transaction strategy.

## 3. Trigger validation in Spring MVC

In an MVC controller, `@Valid` or the corresponding validation trigger can ask Spring to validate a bound object. A `BindingResult` placed immediately after that argument receives the errors:

```java
@Controller
class BookFormController {
    @PostMapping("/books")
    String create(@Valid @ModelAttribute("form") CreateBookForm form,
                  BindingResult errors) {
        if (errors.hasErrors()) {
            return "books/new";
        }
        // Call application service and redirect after successful creation.
        return "redirect:/books";
    }
}
```

If an error result parameter is absent or placed incorrectly, Spring may handle validation errors differently than intended. The form view can use the field errors to show accessible, specific feedback. An API endpoint often maps them to a structured `400` response; Chapter 19 covers API design.

Validation does not automatically guarantee that the controller will display the right message. Verify the binding path, constraint, error handling, and view/API response together.

## 4. Direct Spring `Validator`

For custom validation logic, Spring provides a `Validator` contract:

```java
final class CreateBookValidator implements Validator {
    @Override
    public boolean supports(Class<?> type) {
        return CreateBookForm.class.isAssignableFrom(type);
    }

    @Override
    public void validate(Object target, Errors errors) {
        CreateBookForm form = (CreateBookForm) target;
        if (form.getTitle() != null && form.getTitle().contains("\n")) {
            errors.rejectValue("title", "title.newline",
                    "Title must be on one line");
        }
    }
}
```

`supports` states which type the validator handles. `rejectValue` attaches an error to a field path. A global error can be recorded when it does not belong to one field. Keep validators deterministic and side-effect free. They should not send email or update data.

Use Bean Validation for common declarative constraints. Use a custom validator when a rule is specific to the object shape or needs a clear validation API. Keep state-dependent decisions in the service, where the relevant data can be loaded and consistency can be enforced.

## 5. Data binding and mass assignment

Data binding maps request parameters to object properties. If a web form binds directly to a persistence entity, a caller may submit fields the UI never displayed: owner ID, administrator flag, approval status, or database key. This is called mass assignment or over-posting risk.

Use an input DTO/form type that contains only fields the caller may set:

```java
public class CreateBookForm {
    private String title;
    private String author;
    // No id, ownerId, privileged flag, or internal audit fields.
}
```

Then map approved values to the domain command or entity in application code. If using a `WebDataBinder`, allow only expected fields as defense in depth:

```java
@InitBinder("form")
void configureFormBinding(WebDataBinder binder) {
    binder.setAllowedFields("title", "author", "pageCount");
}
```

Binding restrictions supplement a dedicated input type; they do not replace authorization. An attacker may call another endpoint or send unexpected JSON fields, so test the actual boundary.

## 6. Binding errors versus validation errors

A binding error happens when incoming data cannot be converted or assigned, such as `"many"` for an integer property. A validation error happens after binding when a typed value violates a declared rule, such as a negative page count. Both are user-correctable request problems, but their messages can differ.

Avoid returning raw exception messages from conversion. They may contain implementation details or confusing technical language. Map errors to clear text such as “Page count must be a whole number” or “Title is required.” Do not echo untrusted text into HTML without output escaping.

## 7. Formatting and locale

A formatter converts values between text and typed values in a presentation context. Date formats, decimal separators, and number groupings can vary by locale. A form may display a date as `2026-12-12` in one UI and a localized date in another. Keep display formatting at the boundary rather than encoding it into the domain object's `toString()` method.

For a custom value type, a `Formatter<T>` can parse and print values with locale awareness. A `Converter<S,T>` is often better for a simple type conversion where presentation locale is not part of the rule. Chapter 08 introduced these abstractions; this chapter applies them to user input and output.

## 8. Validation strategy by layer

Use multiple layers for different purposes:

1. **Request DTO constraints:** required fields, format, length, and simple ranges.
2. **Application/service rules:** rules involving current application state, identity, or multiple inputs.
3. **Database constraints:** uniqueness, foreign keys, and other integrity requirements that must hold under concurrent operations.

Do not trust a browser's validation as a security boundary. Clients can be modified or bypassed. Validate on the server, authorize the operation, and rely on database constraints for invariants that concurrent requests could otherwise violate.

## 9. Testing validation

Test the constraint behavior directly or through the actual controller boundary. Cover a valid value and representative invalid cases: missing, blank, too long, wrong type, and outside the accepted range. For binding restrictions, submit an unexpected privileged field and verify that it cannot alter protected state.

Avoid testing only that an annotation exists. Test the resulting behavior and response. Keep error text stable enough for users, but do not make clients depend on full prose if the API should expose stable machine-readable error codes.

## Exercises with answers

### Exercise 1: conversion or validation?

The string `"-4"` converts to an integer, but a page count cannot be negative. Which stage rejects it?

**Answer:** Validation rejects it after successful conversion. Conversion establishes that the value is an integer; it does not establish that the value is allowed.

### Exercise 2: choose an input type

A database entity has `id`, `title`, `ownerId`, and `approved`. A public create form should let a user supply a title only. What object should the controller bind?

**Answer:** A dedicated create form/DTO containing only `title`. The server should determine owner identity and approval state through trusted application logic.

### Exercise 3: locate the rule

“Title must not be blank” is a request-shape rule. “The same user may not borrow two copies of the same book simultaneously” depends on existing state. Where should these be enforced?

**Answer:** The blank-title constraint can be on the input DTO and should also be checked where the application requires the invariant. The duplicate active-borrow rule belongs in the service/domain logic and may need a database constraint or transaction-safe enforcement.

### Exercise 4: identify a binding error

The request sends `pageCount=large` for an integer field. Is this normally a conversion/binding error or a range validation error?

**Answer:** It is a conversion/binding error because the text cannot become an integer. A value of `-3` would bind as an integer but fail range validation.

### Exercise 5: protect internal fields

Why is client-side validation insufficient to protect an `approved` field?

**Answer:** A client can be modified or bypassed, and an attacker can send a crafted request directly. The server should not bind that field from public input and should enforce authorization and state changes in trusted application code.

## Challenge: build a safe create-form boundary

Design a form DTO for creating a book with title, author, and page count. Validate lengths and numeric range. Ensure callers cannot set the database ID or approval status. Describe tests for valid input, blank title, malformed page count, and a forged `approved=true` parameter.

### Worked solution

The form type includes only the three allowed fields. Add constraints such as `@NotBlank` and `@Size` to title/author and a positive bound for page count. Let MVC report conversion errors separately from validation errors. In the controller, pass only validated values to a service command; the service creates an entity with server-assigned identity and an unapproved default state. Test that a valid request succeeds, blank title and malformed number return user-safe errors, and a request containing `approved=true` has no way to change the persisted approval status because that property is absent from the input contract.

## Key takeaways

- Conversion answers whether text can become a type; validation answers whether the typed value is acceptable.
- Use validation constraints for simple input rules and services for state-dependent business rules.
- Bind to dedicated input DTOs rather than persistence entities to reduce mass-assignment risk.
- Treat binding errors and validation errors as distinct but user-correctable problems.
- Server-side validation, authorization, and database constraints each protect different boundaries.

## Further reading

- [Spring validation](https://docs.spring.io/spring-framework/reference/core/validation/validator.html)
- [Bean Validation integration](https://docs.spring.io/spring-framework/reference/core/validation/beanvalidation.html)
- [Spring MVC data binding](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-data-binding.html)
