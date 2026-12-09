# Chapter 050 - Apply CORS Rules and Request Throttling

## CORS controls browser cross-origin access

Cross-Origin Resource Sharing (CORS) is a browser mechanism. A server can tell browsers which web origins may read its responses. CORS is not authentication and does not stop command-line clients or other servers from sending requests.

For a browser app hosted on a known origin, allow only that origin and the methods/headers the app needs. Avoid wildcard origins when credentials such as cookies are used. Configure CORS in one deliberate place, and answer preflight `OPTIONS` requests correctly.

Example policy idea (values are illustrative):

```text
Allowed origin: https://app.example.test
Allowed methods: GET, POST, PATCH, DELETE
Allowed headers: Content-Type, Authorization
Credentials: only if the design requires them
```

Do not copy the placeholder host as a real setting. Use the exact trusted origin for each environment.

## Throttling limits repeated requests

Rate limiting restricts request volume over a time window. It can reduce accidental overload and some abuse, but it does not replace authentication, input validation, or infrastructure-level protection. Apply limits by suitable keys such as account, API key, or client IP; take shared proxies and privacy into account.

CodeIgniter provides a Throttler service. A simplified controller check:

```php
$throttler = service('throttler');
$key = 'search:' . $this->request->getIPAddress();

if (! $throttler->check($key, 30, MINUTE)) {
    return $this->response
        ->setStatusCode(429)
        ->setHeader('Retry-After', '60')
        ->setJSON(['error' => ['code' => 'rate_limited', 'message' => 'Try again shortly.']]);
}
```

Use a stable key that does not contain secrets. For multiple application servers, use shared storage if the chosen limiter requires shared counters. Tune the quota to actual usage and return a reasonable retry hint.

## Exercise 1: CORS misconception

Does allowing an origin in CORS prove that requests from it are authorized?

### Answer

No. CORS controls what browsers may expose to web pages. The server must still authenticate and authorize each protected request.

## Exercise 2: Wildcard with cookies

Why is a wildcard origin a poor setting for an API that accepts credentialed browser requests?

### Answer

Credentialed cross-origin access requires a deliberate trusted origin policy. A wildcard is overly broad and is incompatible with credentialed CORS behavior in browsers.

## Exercise 3: Rate limit response

Which status should a client receive after exceeding a request quota?

### Answer

`429 Too Many Requests`, optionally with a safe `Retry-After` value.

## Coding challenge: Protect a search route

Allow at most 20 searches per minute per IP and return JSON with 429 when the limit is reached.

### Solution

```php
$throttler = service('throttler');
$key = 'course-search:' . $this->request->getIPAddress();

if (! $throttler->check($key, 20, MINUTE)) {
    return $this->response
        ->setStatusCode(429)
        ->setHeader('Retry-After', '60')
        ->setJSON([
            'error' => [
                'code' => 'rate_limited',
                'message' => 'Search limit reached. Try again shortly.',
            ],
        ]);
}

// Validate the search query and return a bounded result set.
```

For production, confirm the limiter's storage behavior, consider authenticated-user keys, and monitor false positives.

## Key takeaways

- CORS is a browser access policy, not a security boundary for API identity.
- Allow only the origins, methods, and headers the client requires.
- Throttle expensive routes and handle 429 responses gracefully.
