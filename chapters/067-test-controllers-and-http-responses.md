# Chapter 067 - Test Controllers and HTTP Responses

## Test what a client observes

Feature tests exercise an application through a route or controller and check the HTTP response: status, headers, body, and relevant side effects. They catch integration problems that a unit test cannot, such as a missing route or incorrect response format.

CodeIgniter's test utilities include feature-test helpers. A typical test shape is:

```php
public function testCourseListReturnsJson(): void
{
    $result = $this->get('/api/courses');

    $result->assertOK();
    $result->assertHeader('Content-Type', 'application/json; charset=UTF-8');
}
```

Exact helper method names and content-type formatting may vary with project/framework version. Use the installed test support and assert the behavior contract rather than brittle formatting details.

## Cover success and failure paths

For an API route, test a successful request, malformed or invalid input, unauthenticated access, forbidden access, missing resources, and unexpected failures where appropriate. Use fixtures or factories to create controlled test data. Do not rely on records left by a previous test.

Check that an error response has the expected status and stable JSON error code. Avoid asserting full stack traces or incidental HTML markup.

## Exercise 1: Status assertion

Your protected endpoint must reject a missing token. What status should the feature test expect?

### Answer

Usually `401 Unauthorized`.

## Exercise 2: Route coverage

Why is a unit test of a controller helper not enough to prove `/api/courses` works?

### Answer

It may not exercise route registration, filters, request parsing, response serialization, or framework integration. A feature test covers that boundary.

## Exercise 3: Stable error assertion

What should a test verify in addition to a 422 status for invalid input?

### Answer

Verify the consistent JSON error structure and relevant field/code values, without coupling to irrelevant implementation details.

## Coding challenge: Test a missing course

Write a feature-test outline for `GET /api/courses/999999` returning a safe 404 JSON error.

### Solution

```php
public function testMissingCourseReturnsJsonNotFound(): void
{
    $result = $this->get('/api/courses/999999');

    $result->assertStatus(404);
    $result->assertJSONFragment([
        'error' => [
            'code' => 'course_not_found',
            'message' => 'The requested course was not found.',
        ],
    ]);
}
```

Ensure the test database does not contain that ID and adapt assertion helpers to the test framework version.

## Key takeaways

- Feature tests verify the route and HTTP contract end to end.
- Cover success, validation, authentication, authorization, and missing-resource behavior.
- Assert stable behavior rather than incidental implementation details.
