# Chapter 081 - Review CodeIgniter Concepts with Solved Exercises

## Review method

For each prompt, try to explain the idea in your own words before reading the answer. Then write a tiny example or test that proves you understand it.

## Solved exercises

### 1. Route versus controller

What connects a URL and HTTP method to controller behavior?

**Answer:** A route maps a method/path combination to a controller action. Filters may run around the action.

### 2. Model responsibility

Where should reusable database access and table rules usually live?

**Answer:** In a model or focused data-access layer, rather than duplicated in every controller.

### 3. View escaping

How should a plain-text title be printed in an HTML view?

**Answer:** Escape it for HTML, for example `<?= esc($title) ?>`.

### 4. Validation

Why must an API validate server-side even if the browser validates the same form?

**Answer:** A client can be bypassed or modified. The server is the trusted boundary for data rules.

### 5. Status codes

What is a common status after resource creation?

**Answer:** `201 Created`.

### 6. Authentication and authorization

State the distinction.

**Answer:** Authentication establishes identity; authorization decides whether that identity may perform an action on a resource.

### 7. Database query safety

What should replace string concatenation of request data into SQL?

**Answer:** Use parameterized query-builder/model operations and allowlist identifiers such as sort column names.

### 8. Cache key

What information may need to appear in a cache key for a private dashboard?

**Answer:** Trusted user/tenant context and a version or relevant filter context, so data is not shared across people incorrectly.

### 9. Test environment

Why should integration tests use their own database?

**Answer:** Tests can alter or delete rows, so isolation prevents damage to real data and makes results repeatable.

### 10. Production errors

Where should stack traces go?

**Answer:** Protected server logs; users should receive a safe generic response and, where useful, a request ID.

## Coding challenge: Review a risky endpoint

This pseudo-controller inserts all submitted JSON directly into a model and returns the full row. Name four problems and give the safer approach.

### Solution

1. **Unvalidated fields:** validate the body and allowlist accepted keys.
2. **Client-controlled ownership:** set owner identity from verified server-side authentication.
3. **Possible unsafe data exposure:** build a response with only permitted fields.
4. **No deliberate errors/status:** return validation errors and a `201` success response with a stable shape.
5. **No authorization:** check permission before any protected operation.
6. **No tests:** add success, invalid-input, and cross-user feature tests.

## Key takeaways

- Trace a request from route through filter, controller, service/model, and response.
- Validate and authorize at server boundaries.
- Use tests to demonstrate both allowed and denied behavior.
