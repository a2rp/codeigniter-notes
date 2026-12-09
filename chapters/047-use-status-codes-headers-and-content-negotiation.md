# Chapter 047 - Use Status Codes, Headers, and Content Negotiation

## A response has more than a body

An HTTP response has a status code, headers, and often a body. The status summarizes the outcome; headers describe the response; the body carries data or an explanation.

Common API statuses:

| Status | Meaning | Typical use |
|---|---|---|
| 200 | OK | Successful read or update with a body |
| 201 | Created | A new resource was created |
| 204 | No Content | Successful operation with no body |
| 400 | Bad Request | Malformed request, such as invalid JSON |
| 401 | Unauthorized | Authentication is missing or invalid |
| 403 | Forbidden | Caller is known but lacks permission |
| 404 | Not Found | Resource is unavailable |
| 422 | Unprocessable Content | Input parses but fails validation |
| 429 | Too Many Requests | Rate limit reached |
| 500 | Internal Server Error | Unexpected server failure |

## Set a status and headers in CodeIgniter

```php
return $this->response
    ->setStatusCode(201)
    ->setHeader('X-Request-Id', $requestId)
    ->setJSON(['data' => ['id' => $id]]);
```

Use framework response methods to set headers; do not print raw HTTP headers yourself. Avoid setting a request ID from an arbitrary unvalidated value. A response should not expose secrets in headers.

For a no-content response:

```php
return $this->response->setStatusCode(204);
```

Do not attach a JSON body to 204. For an error, use an appropriate status and the API's consistent error object.

## Content negotiation

The `Accept` request header tells the server which response formats the client can handle. Many JSON APIs support only JSON and should document that behavior. If a client requests an unsupported representation, return a clear client error such as `406 Not Acceptable` where appropriate. The `Content-Type` response header identifies the format being returned; CodeIgniter's JSON response helper sets it for JSON.

Do not trust a client-provided content type as proof that its body is valid. Decode and validate the content.

## Exercise 1: Created resource

What status is appropriate after a successful POST creates a new resource?

### Answer

`201 Created`.

## Exercise 2: Known user without access

Should the API normally return 401 or 403 if the caller is authenticated but lacks permission?

### Answer

`403 Forbidden` describes an authenticated caller who is not allowed to perform the action. Use `401` when authentication is absent or invalid.

## Exercise 3: Successful deletion

If a DELETE endpoint returns no representation, which status is a common choice?

### Answer

`204 No Content`.

## Coding challenge: Return a created response

After inserting a comment and receiving `$id`, return status 201, a JSON data object, and a request ID header.

### Solution

```php
return $this->response
    ->setStatusCode(201)
    ->setHeader('X-Request-Id', $requestId)
    ->setJSON([
        'data' => ['id' => (int) $id],
    ]);
```

Make sure `$requestId` is generated or validated by trusted server code and that no confidential values are included in the response.

## Key takeaways

- Choose status codes that accurately describe the result.
- Headers carry metadata; JSON belongs in the response body.
- Keep content types and error behavior predictable.
