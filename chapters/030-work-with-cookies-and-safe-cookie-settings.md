# Chapter 030 - Work with Cookies and Safe Cookie Settings

## What a cookie is

A cookie is a small value stored by a browser and sent back with later matching requests. Applications use cookies for session identifiers, preferences, and other limited state. A cookie is not a safe place for passwords or private records: the browser stores and transmits it, and the user can inspect or remove it.

For sign-in state, prefer the framework's session and authentication features instead of inventing a custom cookie-based login system.

## Set a preference cookie

CodeIgniter can add a cookie to the response. A preference such as a display theme can be stored as a short-lived value:

```php
use CodeIgniter\Cookie\Cookie;

$cookie = new Cookie('theme', 'dark', [
    'max-age' => 60 * 60 * 24 * 30,
    'path' => '/',
    'secure' => true,
    'httponly' => true,
    'samesite' => 'Lax',
]);

$this->response->setCookie($cookie);
return $this->response;
```

This example assumes HTTPS because a `Secure` cookie is intended to travel only over HTTPS. For local development over plain HTTP, use local settings appropriate to the test environment; do not weaken production settings just to make a local test pass.

`HttpOnly` prevents JavaScript from reading the cookie. `SameSite` helps limit cross-site cookie sending. These flags reduce risk but do not encrypt the cookie's value or replace authorization.

## Read and delete cookies

Read a value from the incoming request:

```php
$theme = $this->request->getCookie('theme');

if (! in_array($theme, ['light', 'dark'], true)) {
    $theme = 'light';
}
```

Validate the value against known options; do not assume a cookie has an allowed value simply because your application previously set it. Delete an application cookie through the response:

```php
$this->response->deleteCookie('theme');
return $this->response;
```

Cookie deletion must use the same name, path, and domain scope as the cookie being removed. Inspect your configured defaults if a cookie remains in the browser.

## Keep cookie values small and non-sensitive

Do not store authentication secrets, sensitive personal data, or authoritative prices in a preference cookie. The client can alter cookie values. If a cookie needs integrity protection, use an appropriate signed mechanism and still validate the associated server-side permissions.

## Exercise 1: Choose an appropriate value

Which is a better cookie value: a display preference such as `dark`, or a user's password?

### Answer

The display preference is appropriate. Never store a user's password in a cookie.

## Exercise 2: What does `HttpOnly` do?

Does the `HttpOnly` flag prevent the browser from sending a cookie to the server?

### Answer

No. It prevents browser JavaScript from reading the cookie. The browser can still send it in matching requests.

## Exercise 3: Trust a cookie?

The browser sends `role=admin`. Should the application grant administrator access based only on that value?

### Answer

No. Cookie values are client-controlled. Use server-verified identity and authorization state.

## Coding challenge: Save a safe theme preference

Accept only `light` or `dark` as a theme preference, choose `light` for any other value, and show the safe setting operation for HTTPS.

### Solution

```php
use CodeIgniter\Cookie\Cookie;

$requestedTheme = $this->request->getPost('theme');
$theme = in_array($requestedTheme, ['light', 'dark'], true)
    ? $requestedTheme
    : 'light';

$cookie = new Cookie('theme', $theme, [
    'max-age' => 60 * 60 * 24 * 30,
    'path' => '/',
    'secure' => true,
    'httponly' => true,
    'samesite' => 'Lax',
]);

$this->response->setCookie($cookie);
return $this->response;
```

The allowlist ensures the stored value is one of two expected choices. In a real form, include CSRF protection and validate the request before setting the cookie.

## Key takeaways

- Cookies are small client-stored values returned with later requests.
- Use secure, HTTP-only, and suitable same-site settings for sensitive cookies.
- Never trust a cookie as proof of role or permission.
- Keep secrets and sensitive data out of custom cookies.
