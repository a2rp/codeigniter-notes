# Chapter 044 - Design REST Endpoints and Resource URLs

## Think in resources

An API exposes resources: things such as courses, lessons, or comments. A resource usually has a stable identifier. Use nouns in paths and HTTP methods to express the action.

| Goal | Method | Example path |
|---|---|---|
| List courses | GET | `/api/courses` |
| Read course 42 | GET | `/api/courses/42` |
| Create a course | POST | `/api/courses` |
| Replace course 42 | PUT | `/api/courses/42` |
| Partially update course 42 | PATCH | `/api/courses/42` |
| Delete course 42 | DELETE | `/api/courses/42` |

Prefer `/courses/42` over action-heavy paths such as `/getCourse?id=42`. The method already tells the caller what kind of operation is intended.

## Nested resources

When a child belongs to a parent, a short nested path can make that relationship clear:

```text
GET  /api/courses/42/lessons
POST /api/courses/42/lessons
GET  /api/courses/42/lessons/7
```

Avoid deeply nested paths. If a path has many levels, use the child resource's own endpoint or query filters instead.

## Add filtering, sorting, and pagination

Query parameters describe which part of a collection the client wants:

```text
GET /api/courses?topic=php&page=2&per_page=10&sort=title
```

Document accepted parameter names and limits. Cap `per_page` so a client cannot accidentally request an enormous response. Treat sort fields as an allowlist; never place an untrusted field name directly into SQL.

## Make paths and behavior predictable

- Use one naming style consistently, commonly plural nouns.
- Keep identifiers in the path and optional collection filters in the query string.
- Use the same response and error shapes across related endpoints.
- Avoid changing the meaning of an existing endpoint without versioning or a migration plan.
- Do not use GET for operations that change server state.

## Exercise 1: Choose a method

Which method and path should create a new lesson under course 42?

### Answer

`POST /api/courses/42/lessons` is a clear choice because POST creates a resource in that collection.

## Exercise 2: Find the unsafe design

An endpoint deletes a record when a user opens `GET /api/deleteCourse?id=42`. What is the design problem?

### Answer

GET should retrieve data and should not cause a destructive change. Use `DELETE /api/courses/42`, with authorization and appropriate safeguards.

## Exercise 3: Design a filtered list

Design a request for the first 20 published articles sorted newest first.

### Answer

One readable design is `GET /api/articles?status=published&page=1&per_page=20&sort=created_at&direction=desc`. The server must validate and allowlist these values.

## Coding challenge: Sketch a library API

Design endpoints to list books, read one book, add a book, and list a book's reviews.

### Solution

```text
GET  /api/books
GET  /api/books/15
POST /api/books
GET  /api/books/15/reviews
```

Use a consistent JSON representation, validate submitted fields, and require the appropriate permissions for writes.

## Key takeaways

- Model URLs around resources and use HTTP methods for operations.
- Keep collection filters in query parameters and bound their values.
- Predictability matters more than clever endpoint names.
