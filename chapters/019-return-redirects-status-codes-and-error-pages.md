# Chapter 019 - Return Redirects, Status Codes, and Error Pages

## A response tells the client what happened

An HTTP response contains a status code, headers, and a body. A browser can display an HTML body, follow a redirect, or show an error page. An API client may read a JSON body and use the status code to decide what to do.

Common status codes include:

- `200 OK`: the request succeeded and the response contains the requested result.
- `201 Created`: a resource was created successfully.
- `302 Found`: the client should temporarily navigate to another location.
- `400 Bad Request`: the request is invalid or malformed.
- `401 Unauthorized`: authentication is missing or invalid.
- `403 Forbidden`: the user is known but is not allowed to perform the action.
- `404 Not Found`: the requested resource does not exist or is not available.
- `422 Unprocessable Content`: the request structure is understood but its submitted values fail validation, when that status fits the API design.
- `500 Internal Server Error`: an unexpected server failure occurred.

Choose a status that matches the result. Do not return `200` for a failed operation simply because the application managed to render an error message.

## Redirect after a successful form

After a browser form saves successfully, redirecting to a result page helps prevent the browser from resubmitting the form on refresh:

```php
return redirect()->to('/courses')
    ->with('message', 'Course created.');
```

The flash message is temporary session data intended to survive the redirect. Display it in the next response using escaped output.

If validation fails, return the form with the validation errors or redirect back with input, according to the application's form flow:

```php
return redirect()->back()->withInput();
```

Do not put secrets or sensitive personal information into flash messages or query strings.

## Return JSON with a status

```php
return $this->response
    ->setStatusCode(201)
    ->setJSON([
        'id' => $courseId,
        'message' => 'Course created',
    ]);
```

The JSON response gives the client a machine-readable result. Return a validation error with a suitable client-error status and a stable error structure. Avoid sending stack traces, SQL messages, or secret configuration to clients.

## Handle missing pages and records

For an unknown course ID, return a not-found result. CodeIgniter's page-not-found exception can be used to invoke the application's 404 handling:

```php
use CodeIgniter\Exceptions\PageNotFoundException;

if ($course === null) {
    throw PageNotFoundException::forPageNotFound();
}
```

Use a friendly error page for browser requests and a predictable JSON error for API requests. Do not leak whether a private resource exists if the application's security policy requires hiding that information.

## Exercise 1: Choose a status

A course was created successfully by an API request. Which status code is a good choice?

### Answer

`201 Created` is a suitable status because the request created a resource.

## Exercise 2: Refresh after form submission

Why redirect after a successful browser form submission?

### Answer

The redirect follows the Post/Redirect/Get pattern. Refreshing the final page repeats a GET rather than resubmitting the original POST.

## Exercise 3: Avoid leaking an error

Should a production JSON error include a database password and full stack trace to help a user report the issue?

### Answer

No. Return a safe message and a request or error identifier when useful. Keep detailed diagnostics in protected server logs.

## Coding challenge: Return a created response

Write a controller response for a newly created course with ID `42`. Return JSON, status `201`, and a message.

### Solution

```php
return $this->response
    ->setStatusCode(201)
    ->setJSON([
        'id' => 42,
        'message' => 'Course created',
    ]);
```

The API client can inspect the status and parse the JSON body. In a real application, use the identifier returned by the successful database insert rather than hard-coding `42`.

## Key takeaways

- Status codes communicate success, redirects, client errors, and server errors.
- Redirect after a successful browser form submission.
- Use an appropriate response type for HTML pages and APIs.
- Keep secrets and diagnostic details out of public responses.
