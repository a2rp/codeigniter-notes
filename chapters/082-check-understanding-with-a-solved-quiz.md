# Chapter 082 - Check Understanding with a Solved Quiz

Try each question before checking the answer.

## Questions and answers

### 1. Which HTTP method normally retrieves a resource?

A. POST  B. GET  C. DELETE

**Answer:** B. GET.

### 2. What does a model commonly do?

A. Define reusable data access  B. Style the page  C. Start the web server

**Answer:** A. A model or data-access layer encapsulates queries and data rules.

### 3. What does `esc($value)` help with in a CodeIgniter HTML view?

A. Encrypting a password  B. Escaping output for HTML  C. Validating a database connection

**Answer:** B. It escapes output for the selected context, commonly HTML by default.

### 4. What is a typical response after successful resource creation?

A. 201  B. 401  C. 500

**Answer:** A. `201 Created`.

### 5. What should a server do with a missing required title?

A. Silently save an empty string  B. Validate and return a useful client error  C. Reveal a stack trace

**Answer:** B. Validate input and return the API's stable error format, often with status 422 for syntactically valid but invalid content.

### 6. Which is authentication?

A. Confirming caller identity  B. Checking if caller owns a course  C. Escaping a title

**Answer:** A. Authentication confirms identity. Ownership is an authorization check.

### 7. Why is a user ID supplied in JSON not proof of identity?

**Answer:** The caller can change request data. Use identity established by a trusted authentication mechanism.

### 8. Where should production stack traces be exposed?

**Answer:** They should not be shown to public users. Keep diagnostics in protected logs and return a safe error.

### 9. What is a safe approach to changing a large schema across rolling deployments?

**Answer:** Use backward-compatible expand-and-contract steps so old and new application instances can run safely during transition.

### 10. Why use an isolated test database?

**Answer:** Tests may modify or erase records. An isolated disposable database protects real data and makes runs repeatable.

## Coding challenge: Choose the response

An authenticated user submits valid JSON to create a course. The server stores it successfully. State an appropriate status and response body shape.

### Solution

Return status `201 Created` and a JSON object such as:

```json
{
  "data": {
    "id": 42,
    "title": "Intro to PHP"
  }
}
```

Include only fields the caller is permitted to see. If the body is invalid, use the API's error shape; if the caller lacks permission, return a suitable authorization status.

## Score guide

- **9–10 correct:** explain the concepts aloud and build a small feature.
- **6–8 correct:** revisit the chapters related to missed answers, then retry.
- **0–5 correct:** review foundation, routes, data, security, and testing before continuing.

The score is a study aid, not a substitute for writing and testing code.
