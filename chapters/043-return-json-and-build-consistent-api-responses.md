# Chapter 043 - Return JSON and Build Consistent API Responses

## Why APIs use JSON

A browser page usually returns HTML for people to read. An API often returns JSON so another program can read fields predictably. JSON supports objects, arrays, strings, numbers, booleans, and `null`.

Example response:

```json
{
  "data": {
    "id": 42,
    "title": "PHP Basics"
  }
}
```

Keep the shape consistent across endpoints. If every success response uses a different structure, clients need extra special cases.

## Return JSON from a controller

```php
public function show(int $id)
{
    $course = $this->courseModel->find($id);

    if ($course === null) {
        return $this->response
            ->setStatusCode(404)
            ->setJSON([
                'error' => [
                    'code' => 'course_not_found',
                    'message' => 'The requested course was not found.',
                ],
            ]);
    }

    return $this->response->setJSON([
        'data' => [
            'id' => (int) $course['id'],
            'title' => $course['title'],
        ],
    ]);
}
```

The framework encodes the array as JSON and sets an appropriate response content type. Select only fields the API is allowed to expose; do not return internal columns by accident.

## Use status codes and a stable error shape

Use a success status for a successful request, `201` when a resource is created, `404` when an item is unavailable, and a suitable client-error status for invalid input. Keep an error format such as:

```json
{
  "error": {
    "code": "validation_failed",
    "message": "Check the submitted fields.",
    "fields": {
      "title": "A title is required."
    }
  }
}
```

Avoid returning stack traces, SQL statements, filesystem paths, or credential values. Put diagnostic details in protected logs and give the client a request ID if support teams need to investigate.

## Do not expose model records blindly

Returning `$course` directly may include internal values such as owner ID, moderation notes, or timestamps that were not intended for clients. Construct a response array with the allowed fields. This also lets you change internal schema without unintentionally changing the public API.

## Exercise 1: Choose a response type

Should an API that expects JSON return an HTML error page for every validation failure?

### Answer

No. Return a consistent JSON error body with an appropriate status so the client can process it.

## Exercise 2: Filter response fields

The model record contains `title`, `owner_id`, and `internal_review_note`. Which fields should a public course response include?

### Answer

Only fields intended for public display, such as `title`. Do not return `owner_id` or internal review notes unless there is an explicit access-controlled reason.

## Exercise 3: Status for a missing course

What status should the API normally return when the course ID does not identify an available course?

### Answer

Return `404 Not Found`, with a safe and consistent JSON error structure.

## Coding challenge: Create a consistent course response

Write a controller response that returns a course's ID and title under `data`, or a 404 error object when no course exists.

### Solution

```php
$course = $this->courseModel->find($id);

if ($course === null) {
    return $this->response
        ->setStatusCode(404)
        ->setJSON([
            'error' => [
                'code' => 'course_not_found',
                'message' => 'The requested course was not found.',
            ],
        ]);
}

return $this->response->setJSON([
    'data' => [
        'id' => (int) $course['id'],
        'title' => $course['title'],
    ],
]);
```

The explicit response shape avoids exposing model columns that are not part of the public contract.

## Key takeaways

- JSON gives API clients structured data.
- Use stable success and error shapes with meaningful status codes.
- Return only fields the client is permitted to see.
- Keep diagnostic details in protected server logs.
