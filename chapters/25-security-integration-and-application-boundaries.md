# Chapter 25: Security Integration and Application Boundaries

Spring Framework provides the application container and web infrastructure. Spring Security is a separate project that integrates with Spring applications to provide authentication, authorization, password handling, and protection against common web attacks. Adding a dependency does not make an application secure by itself; the application must define access rules and test them.

## 1. Authentication and authorization

- **Authentication** answers: “Who is making this request?”
- **Authorization** answers: “May this identity perform this operation?”

A successful login does not grant every permission. A reader may view books but not delete them. An administrator may manage accounts. Make access decisions for server-side operations, not only for frontend buttons.

Use least privilege: give a user, service account, and database only the capabilities they need. Deny by default when the policy is unclear.

## 2. Security filter chain

In servlet applications, Spring Security integrates through a filter chain before MVC controller handling. Filters can establish a security context, process authentication, apply CSRF protection, and authorize the request. This is why security is not merely a controller annotation or MVC interceptor.

A modern Java configuration commonly defines a `SecurityFilterChain` bean:

```java
@Bean
SecurityFilterChain applicationSecurity(HttpSecurity http) throws Exception {
    http.authorizeHttpRequests(authorize -> authorize
            .requestMatchers("/public/**").permitAll()
            .requestMatchers(HttpMethod.DELETE, "/api/books/**")
                    .hasRole("LIBRARIAN")
            .anyRequest().authenticated());
    return http.build();
}
```

This example allows public routes, restricts deletes to a role, and requires authentication elsewhere. It intentionally does not disable CSRF. Real configuration must also choose an authentication mechanism, error behavior, session policy, CORS rules, and any required headers. Keep rules explicit and review matcher order because a broad earlier rule can shadow a narrower one.

Spring Security APIs evolve. Check the reference documentation matching the exact Spring Security release; older tutorials may use APIs that are deprecated or removed.

## 3. Role names and authorities

An authority is a permission granted to an identity. A role is a convention for grouping authorities. With `hasRole("LIBRARIAN")`, Spring Security commonly looks for an authority named `ROLE_LIBRARIAN`. With `hasAuthority("book:delete")`, the authority string can express a more fine-grained permission.

Choose a consistent vocabulary. A small application might use roles; a larger system may use permissions and resource ownership. Avoid giving users a role because its name sounds close to the desired action—verify the actual authorization rule.

## 4. Method-level authorization

Request-level rules protect URL paths. Method-level rules can protect a business operation even when it is called from another entry point:

```java
@Configuration
@EnableMethodSecurity
class MethodSecurityConfiguration {
}

@Service
class CatalogAdminService {
    @PreAuthorize("hasRole('LIBRARIAN')")
    public void removeBook(long id) {
        // application operation
    }
}
```

Method security is also proxy/interceptor-based and has call-boundary considerations. A self-invocation may not pass through the proxy. More importantly, authorization may depend on the specific resource: ensure the user is allowed to manage *this* book, not merely that the user has some general role.

Keep resource ownership checks close to the service/domain operation, and test both allowed and denied identities. Do not rely on the UI or URL obscurity as authorization.

## 5. Password storage

Passwords should not be stored as plaintext or reversibly encrypted values. Password storage uses a one-way, deliberately expensive password hashing function with a salt, which makes large-scale guessing more costly if the database is exposed.

Spring Security provides a `PasswordEncoder` abstraction and a delegating encoder factory in common releases:

```java
@Bean
PasswordEncoder passwordEncoder() {
    return PasswordEncoderFactories.createDelegatingPasswordEncoder();
}
```

When a user registers, encode the password before storing it. During authentication, use the encoder's matching operation; do not decode and compare strings. Never log password inputs. Do not write your own password hashing algorithm. Choose and configure an encoder supported by the exact Security version and application requirements.

If a password database has been exposed, rotate or reset credentials according to incident policy. Hashing does not make a weak password safe; enforce reasonable password and login-rate policies.

## 6. Sessions, cookies, and tokens

Traditional web applications often use server-side sessions and browser cookies. A token-based API may use bearer credentials. These designs have different storage, expiration, revocation, CSRF, and scaling concerns.

Do not add JWT merely because an API returns JSON. Use a session or token mechanism that fits the clients and threat model. Protect credentials in transit with TLS, keep them out of logs and URLs, expire them appropriately, and support revocation or rotation where required.

## 7. CSRF protection

Cross-Site Request Forgery (CSRF) abuses a browser's tendency to attach ambient credentials, such as cookies, to requests initiated by another site. For browser applications that authenticate with cookies, CSRF protection is generally important for state-changing requests. Spring Security's servlet support enables CSRF protection by default in common configurations.

Do not disable CSRF globally just to make a POST test pass. Include the required token in the form/client and test it. For APIs that use bearer tokens not automatically attached by the browser, the CSRF analysis can differ; base the decision on actual credential transport and client behavior, not on the fact that the endpoint returns JSON.

## 8. CORS is different from security

Cross-Origin Resource Sharing (CORS) controls whether browser JavaScript from one origin may read a response from another origin. It does not authenticate a user and does not stop command-line clients from making requests. Configure the exact allowed origins, methods, headers, and credential behavior needed by the frontend.

Avoid wildcard origins with credentials. CORS configuration should align with security configuration and be tested from the browser origin the application actually serves.

## 9. Secure boundaries and data access

Validate external data, authorize before sensitive operations, use parameterized SQL, and return DTOs that omit secrets. Do not trust an `ownerId`, role, price, or approval flag supplied by the client. Derive identity from the authenticated principal and make sensitive changes through service methods.

Use secure transport. Store secrets outside source control. Limit administrative endpoints and management data. Keep dependencies updated according to the project's maintenance process and review advisories through trusted sources.

## 10. Authentication failure versus authorization failure

Common HTTP behavior is `401` when authentication is missing/invalid and `403` when an authenticated identity lacks permission. Some systems intentionally hide resource existence and return `404` for unauthorized resources. Choose a consistent policy and avoid leaking sensitive resource identifiers.

Return safe messages. Detailed security diagnostics belong in protected server logs with correlation IDs; never expose token parsing internals or stack traces to callers.

## 11. Test the security policy

Test a matrix of identities and actions:

| Identity | Read books | Create | Delete |
|---|---:|---:|---:|
| Anonymous | public or denied by policy | denied | denied |
| Reader | allowed | policy-dependent | denied |
| Librarian | allowed | allowed | allowed |

Also test invalid credentials, expired sessions/tokens, CSRF-protected writes, CORS preflight if relevant, and resource ownership. Use Spring Security's test support or a controlled test identity; never use real production credentials in tests.

## Exercises with answers

### Exercise 1: separate concepts

A user logs in successfully but tries to delete a book without permission. Is the problem authentication or authorization?

**Answer:** Authorization. The system knows who the user is, but the user may not perform the delete operation.

### Exercise 2: frontend control

The delete button is hidden for readers. Is that sufficient to protect the delete endpoint?

**Answer:** No. A caller can send an HTTP request directly. Enforce the permission on the server and test that unauthorized requests are rejected.

### Exercise 3: passwords

Should an application decrypt a stored password during login and compare it with the submitted one?

**Answer:** No. Passwords should be stored using a one-way password encoder. Use the encoder's match operation to compare the candidate password safely.

### Exercise 4: CSRF decision

A browser app uses a session cookie to authenticate and has a state-changing POST. Why should CSRF protection remain enabled?

**Answer:** The browser may automatically attach the session cookie to a forged cross-site request. CSRF protection requires a separate token or equivalent defense.

### Exercise 5: CORS

Does allowing `https://app.example.com` through CORS prove that a user from that page has permission to delete a book?

**Answer:** No. CORS is a browser origin policy; authorization must independently check the authenticated user's permission and resource ownership.

## Challenge: write an authorization matrix

For a library API, define access for anonymous visitors, signed-in readers, and librarians. Include read, create, update, delete, and access to another user's private reading list. State where rules belong.

### Worked solution sketch

- Anonymous: read public catalog only; no writes or private lists.
- Reader: read public catalog, create/update their own list, no delete of catalog books.
- Librarian: manage catalog records; private lists remain visible only to their owner unless an audited administrative function is explicitly required.

Enforce broad route rules in the filter chain and resource-specific ownership in service/method authorization. Derive user identity from the security context, not request fields. Test every allowed and denied row, including attempts to substitute another user's list ID.

## Key takeaways

- Spring Security is a separate project that integrates with Spring Framework applications.
- Authentication establishes identity; authorization checks permission and resource ownership.
- Protect requests at the filter/security boundary and sensitive operations at the service boundary.
- Store passwords with a supported one-way password encoder; never log or encrypt them reversibly.
- CSRF and CORS solve different problems; cookie-based browser authentication needs a deliberate CSRF strategy.
- Test denied as carefully as allowed behavior, and never rely on the frontend for access control.

## Further reading

- [Spring Security servlet Java configuration](https://docs.spring.io/spring-security/reference/servlet/configuration/java.html)
- [Request authorization](https://docs.spring.io/spring-security/reference/servlet/authorization/authorize-http-requests.html)
- [Password storage](https://docs.spring.io/spring-security/reference/features/authentication/password-storage.html)
- [CSRF protection](https://docs.spring.io/spring-security/reference/servlet/exploits/csrf.html)
