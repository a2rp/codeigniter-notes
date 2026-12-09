# Chapter 021 - Read Query Strings, Form Data, and Request Headers

## Treat every request value as untrusted

A browser or API client controls the values it sends. A URL query parameter, form field, header, cookie, and JSON body can all be missing or unexpected. Read the value from the request object, validate its shape, and apply the application's rules before using it.

CodeIgniter controllers can access the current request through `$this->request`.

## Read query parameters

Query parameters appear after `?` in a URL:

```text
/courses?page=2&search=php
```

Read them explicitly:

```php
$page = $this->request->getGet('page');
$search = $this->request->getGet('search');
```

A query value arrives as user-controlled input. Check that page is a valid positive number and limit how much data a search can request. Do not place a raw search string into SQL.

## Read POST form values

```php
$title = $this->request->getPost('title');
$description = $this->request->getPost('description');
```

Validate the fields before saving them. `getPost()` being able to read a value does not mean that value is valid or safe for every use.

## Read JSON request bodies

An API client may send a JSON body. CodeIgniter can decode it into an object or associative array:

```php
$payload = $this->request->getJSON();
$title = $payload->title ?? null;
```

If you request an associative array, use the supported argument for the installed CodeIgniter version, then consistently read the result as an array. Handle a missing or invalid body and validate required properties before acting.

## Inspect method and headers

```php
$method = $this->request->getMethod();
$contentType = $this->request->getHeaderLine('Content-Type');
$accept = $this->request->getHeaderLine('Accept');
```

Headers can help identify the content type or response format a client expects. A client can send arbitrary header values, so do not treat a header as proof of identity unless it is part of a verified authentication mechanism.

## Prefer explicit getters

Use a getter that says where the value comes from, such as `getGet()` or `getPost()`. A generic getter can hide whether the value came from query, form, cookie, or another source. Clear sources make code easier to review and avoid accidental precedence rules.

## Exercise 1: Read a query value

Which method reads the `page` value from the query string?

### Answer

Use `$this->request->getGet('page')`.

## Exercise 2: Should a header be trusted?

Can a client-provided `X-User-Id` header alone prove which user is signed in?

### Answer

No. A caller can send arbitrary headers. Identity must come from a verified authentication mechanism, and the application must authorize the action.

## Exercise 3: Read a form field

Which request method is appropriate for reading the submitted `title` form field?

### Answer

Use `$this->request->getPost('title')`, then validate the value before saving or displaying it.

## Coding challenge: Validate a page query parameter

Read the `page` query value, accept only a positive integer, and use `1` when it is absent or invalid.

### Solution

```php
$rawPage = $this->request->getGet('page');
$page = filter_var($rawPage, FILTER_VALIDATE_INT, [
    'options' => ['min_range' => 1],
]);

if ($page === false) {
    $page = 1;
}
```

The value is still subject to application limits. For example, the controller can cap the page size or let the pagination library handle the page range.

## Key takeaways

- Read request data through the request object.
- Use explicit getters for query, form, and header values.
- Validate values before using them.
- Client-controlled headers and fields are not proof of identity or permission.
