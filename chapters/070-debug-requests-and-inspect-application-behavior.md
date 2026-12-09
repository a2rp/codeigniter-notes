# Chapter 070 - Debug Requests and Inspect Application Behavior

## Reproduce before changing code

Debugging starts with a repeatable description: what request or command was run, what was expected, and what actually happened. Record the environment, framework version, and safe error/request ID. Do not paste secrets into a report.

Use a small loop:

1. Reproduce the failure with the smallest input.
2. Read the first meaningful error and follow its stack trace locally.
3. Check route registration, filters, input shape, and configuration.
4. Add a focused test for the expected behavior.
5. Make one change, rerun the test, then run the relevant suite.

## Common investigation points

- A 404 may mean a missing route, wrong HTTP method, route order issue, or an unavailable resource.
- A 403 may come from a filter or resource policy.
- A database failure may be a migration mismatch, wrong environment, missing constraint, or query issue.
- A blank page may be a production-safe error response; inspect protected logs rather than enabling public debug output.
- A class not found may involve namespace or autoload configuration.

Use `php spark routes` to inspect routes and the configured logs/test suite to find more context. Avoid debugging by changing several unrelated settings at once.

## Exercise 1: Route returns 404

What should you verify before assuming the controller is broken?

### Answer

Verify the route path, HTTP method, route definition/order, namespace/controller target, and whether the resource actually exists.

## Exercise 2: Production error

What is safer than enabling detailed errors on a public production site?

### Answer

Use protected server logs and a request ID, reproduce in a safe non-production environment, and return a generic public error.

## Exercise 3: Multiple changes

Why make one change at a time while debugging?

### Answer

It makes cause and effect clearer and reduces the chance of hiding the original defect with another change.

## Coding challenge: Diagnose a missing API route

The expected endpoint is `GET /api/books`, but it returns 404. Give a concise investigation sequence.

### Solution

```text
1. Run php spark routes and confirm GET api/books is registered.
2. Check the route group prefix, controller namespace, and method name.
3. Confirm the request uses GET and the correct base URL.
4. Inspect filters and environment route configuration.
5. Add/run a feature test for the route, then inspect protected logs if dispatch still fails.
```

## Key takeaways

- Reproduce, isolate, and verify rather than guessing.
- Check routes, filters, environment, and data before rewriting controllers.
- Use protected logs and tests; keep production errors safe.
