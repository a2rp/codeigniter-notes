# Chapter 048 - Protect API Endpoints with Authentication

## Authentication answers “who is calling?”

Authentication verifies a caller's identity. Authorization, covered next, decides what that caller may do. A public read endpoint may need no login; creating or changing private data usually does.

Common API approaches include:

- **Session cookie:** useful when a browser application and API share a carefully configured origin and session lifecycle.
- **Bearer token:** the client sends a short-lived credential in `Authorization: Bearer <token>`.
- **Signed service credential:** appropriate for trusted server-to-server communication, with rotation and restricted permissions.

Never put credentials in a URL. URLs are copied into logs, histories, and analytics. Send secrets only over HTTPS and never commit them to source control.

## Require authentication through a filter

An authentication filter can check a request before it reaches a controller. The following is a simplified flow rather than a complete token implementation:

```php
public function before(RequestInterface $request, $arguments = null)
{
    $header = $request->getHeaderLine('Authorization');

    if (! str_starts_with($header, 'Bearer ')) {
        return service('response')
            ->setStatusCode(401)
            ->setJSON(['error' => ['code' => 'unauthenticated', 'message' => 'Sign in to continue.']]);
    }

    $token = substr($header, 7);
    $identity = $this->tokenService->verify($token);

    if ($identity === null) {
        return service('response')
            ->setStatusCode(401)
            ->setJSON(['error' => ['code' => 'invalid_token', 'message' => 'Sign in to continue.']]);
    }

    // Store the verified identity in a trusted request-scoped service.
}
```

`verify()` must perform real signature/expiry checks using a suitable, maintained authentication component. Do not invent your own token format or accept an identity supplied in a request field. Register the filter for protected routes and leave only intentional endpoints public.

## Credential handling basics

- Store passwords using the platform's password hashing facilities; never store plaintext passwords.
- Compare secrets safely and rotate/revoke tokens when exposed or no longer needed.
- Keep tokens short-lived where practical and use refresh/revocation policies.
- Avoid logging authorization headers or full tokens.
- Return a generic authentication error that does not reveal whether an account exists.

## Exercise 1: Identity or permission?

Does authentication answer whether a member can delete a particular course?

### Answer

No. Authentication establishes the member's identity. Authorization determines whether that member can delete that course.

## Exercise 2: Token in a query string

Why is `/api/profile?token=secret-value` a poor design?

### Answer

URLs can appear in browser history, proxy logs, and analytics. Use a protected header or secure session cookie according to the client architecture.

## Exercise 3: Missing credential

What response should a protected endpoint return when no valid credentials are supplied?

### Answer

Usually `401 Unauthorized` with a safe, consistent JSON error. Do not disclose sensitive account details.

## Coding challenge: Protect a profile endpoint

Describe the safe request flow for `GET /api/profile` using a bearer token.

### Solution

1. A route filter reads the Authorization header and rejects a missing or malformed bearer credential with 401.
2. A maintained token service verifies signature, expiry, and revocation, then returns a trusted identity or rejects it.
3. The controller loads the profile for that verified identity, selects only allowed fields, and returns JSON.
4. Failures are logged without recording the token itself.

## Key takeaways

- Verify identity before protected controller work.
- Use filters to apply authentication consistently.
- Treat tokens as secrets and keep authentication separate from permissions.
