# Chapter 08: SpEL and Type Conversion

Spring Expression Language (SpEL) lets configuration and framework integrations evaluate expressions against objects and application context data. Spring's conversion system turns values between types, such as text from configuration into an integer. Both features are useful, but simple, explicit Java is often easier to maintain than a complex expression.

## 1. What SpEL does

An expression can read a property, call a method, compare values, or combine values. SpEL appears in places such as annotation attributes, configuration, and expression-based security or caching integrations. It is not a replacement for writing ordinary business rules in Java.

A basic expression can be parsed and evaluated with Spring's expression API:

```java
ExpressionParser parser = new SpelExpressionParser();
Expression expression = parser.parseExpression("5 * 3");
Integer result = expression.getValue(Integer.class);
System.out.println(result); // 15
```

The parser converts the text to an expression object. `getValue(Integer.class)` asks for a result of a particular type. Parsing and evaluation can fail, so configuration that contains expressions should be validated at startup.

## 2. Evaluate an expression against a root object

An expression can access properties on a root object:

```java
final class BookPrice {
    private final BigDecimal amount;

    BookPrice(BigDecimal amount) {
        this.amount = amount;
    }

    public BigDecimal getAmount() {
        return amount;
    }
}

BookPrice price = new BookPrice(new BigDecimal("12.50"));
Expression expression = parser.parseExpression("amount");
BigDecimal value = expression.getValue(price, BigDecimal.class);
```

The expression uses the JavaBean property `amount`. This can be useful in a framework integration, but application code that only needs `price.getAmount()` is usually clearer with the ordinary method call.

## 3. Configure a restricted evaluation context

Some expressions refer to variables or properties. Evaluation contexts control what expressions can access. A `SimpleEvaluationContext` is designed for a restricted subset of features and is a safer starting point for data-binding-style expression evaluation than granting broad reflective capabilities.

```java
SimpleEvaluationContext context = SimpleEvaluationContext
        .forReadOnlyDataBinding()
        .build();

Expression expression = parser.parseExpression("amount");
BigDecimal amount = expression.getValue(context, price, BigDecimal.class);
```

Use the least powerful evaluation context that satisfies the task. A `StandardEvaluationContext` provides more capabilities and should not be applied casually to arbitrary input.

## 4. Expressions in configuration

In configuration, `@Value` can use a SpEL expression:

```java
@Component
class DisplaySettings {
    private final String label;

    DisplaySettings(@Value("#{'Spring' + ' Framework'}") String label) {
        this.label = label;
    }
}
```

For ordinary external configuration, a property placeholder is often more appropriate:

```java
@Value("${catalog.label}")
String label;
```

Use SpEL when an expression is genuinely needed; use a property key for a configuration value. A complicated expression hidden in an annotation can be harder to validate, document, and test than a small factory method.

## 5. Never evaluate arbitrary user input as an expression

An expression language can expose powerful operations depending on the parser and context. If an attacker controls the expression string and the context has broad access, the expression may access data or invoke operations the user should not control.

Safer guidelines:

- do not pass request text directly to a general-purpose SpEL parser;
- use `SimpleEvaluationContext` with the minimum required capabilities for constrained data access;
- keep expressions in trusted configuration, not untrusted form fields;
- validate and restrict any supported expression format;
- prefer an explicit allowlist of operations over arbitrary evaluation.

An expression parser is not a safe “calculator” just because one demo used `5 * 3`. Its capabilities depend on context and configuration.

## 6. Spring's type conversion service

Configuration and web data often arrive as text but application code needs typed values. Spring's `ConversionService` provides a consistent place to convert common values.

```java
ConversionService conversion = new DefaultConversionService();
Integer limit = conversion.convert("25", Integer.class);
```

Conversion can fail if the input does not fit the target type. For example, converting `"many"` to an integer should not silently become zero. Validate converted values after conversion, because syntactically valid values may still violate business limits.

## 7. Register a custom Converter

Suppose a configuration value uses a compact `width x height` format:

```java
record PageSize(int width, int height) {}

final class StringToPageSize implements Converter<String, PageSize> {
    @Override
    public PageSize convert(String source) {
        String[] parts = source.toLowerCase(Locale.ROOT).split("x");
        if (parts.length != 2) {
            throw new IllegalArgumentException("Expected WIDTHxHEIGHT");
        }
        return new PageSize(Integer.parseInt(parts[0].trim()),
                Integer.parseInt(parts[1].trim()));
    }
}
```

Register the converter with a `ConversionService`:

```java
DefaultConversionService conversion = new DefaultConversionService();
conversion.addConverter(new StringToPageSize());
PageSize size = conversion.convert("800x600", PageSize.class);
```

The custom format should be documented and parsed strictly. In a modern Java project, a record is a convenient immutable value type; use a regular class if your Java baseline does not support records. A production converter may report a framework-specific conversion exception and should define clear behavior for malformed values.

## 8. Converter versus Formatter

A `Converter<S,T>` converts from one Java type to another. A `Formatter<T>` is aimed at parsing and printing a type in a user-facing context, often with locale-aware behavior. For example, date and number formatting may vary by locale, while a converter from a string ID to a domain object is usually not a presentation concern.

Keep web-specific formatting at the boundary. Do not make a domain object depend on a particular display locale merely to convert itself to a string.

## 9. Common mistakes

- **Using SpEL for simple work:** an expression adds indirection where a Java method or property placeholder is clearer.
- **Wrong root object:** an expression refers to a property that the actual root type does not have.
- **Conversion failure:** external text is malformed or outside the target type's valid range.
- **Validation skipped:** conversion succeeds, but the resulting value is invalid for the application (for example, a negative page size).
- **Unsafe evaluation:** user-controlled text is parsed with a powerful evaluation context.
- **Locale confusion:** a value such as `1,234` may mean different things under different locale conventions. Use a locale-aware formatter at UI boundaries where needed.

## Exercises with answers

### Exercise 1: choose the simpler tool

You need a database URL from a properties file. Should you use a SpEL expression or a property placeholder?

**Answer:** Use a property placeholder or a typed configuration object. It is an external value, not a calculation that requires expression-language features.

### Exercise 2: expression root

What does an expression like `amount` need in order to resolve the value?

**Answer:** It needs a root object whose exposed property is named `amount`, or another configured variable/property source that makes the name available.

### Exercise 3: user input safety

A user submits a text box that your application feeds to a SpEL parser. What is the principal concern?

**Answer:** The expression may execute more capabilities than intended depending on its evaluation context. Do not evaluate arbitrary user-controlled expressions; use a restricted context and preferably an explicit, limited input format.

### Exercise 4: conversion versus validation

The text `-5` converts successfully to an integer used as a maximum upload size. Is the value necessarily valid?

**Answer:** No. Conversion only changes the type. The application must also validate that the value is positive and within allowed limits.

### Exercise 5: formatter purpose

Why might a `Formatter` be more suitable than a generic converter for displaying a date to a user?

**Answer:** Formatting often depends on locale and presentation rules. A formatter is designed for parsing/printing in such contexts, while a converter handles type-to-type transformations.

## Challenge: parse a safe page-size setting

Implement a converter for `WIDTHxHEIGHT`, register it, and reject zero or negative dimensions. Then test one valid value and two invalid values.

### Worked solution sketch

Split exactly once into two numeric parts; catch parse failures and report a clear invalid-value error. After parsing, check that both dimensions are greater than zero. A valid input such as `800x600` should produce a `PageSize(800, 600)`. Inputs such as `800-by-600`, `0x300`, or `abcx600` should fail. Unit-test the converter directly; a Spring context test is only necessary if you also need to verify converter registration in the target configuration.

## Key takeaways

- SpEL evaluates expressions against a root object or controlled evaluation context.
- Use the least powerful context and never evaluate arbitrary user-controlled expressions.
- Prefer placeholders for plain configuration and Java for ordinary business rules.
- `ConversionService` centralizes type conversion, while validation checks domain constraints after conversion.
- Use converters for type transformations and formatters for locale-aware presentation.

## Further reading

- [Spring Expression Language](https://docs.spring.io/spring-framework/reference/core/expressions.html)
- [Type conversion](https://docs.spring.io/spring-framework/reference/core/validation/convert.html)
- [Field formatting](https://docs.spring.io/spring-framework/reference/core/validation/format.html)
