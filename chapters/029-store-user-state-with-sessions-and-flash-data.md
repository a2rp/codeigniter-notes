# Chapter 029 - Store User State with Sessions and Flash Data

## Why use a session

HTTP requests are independent: the server does not automatically remember that one request came from the same browser as an earlier request. A session provides a way to associate a small amount of server-side state with a browser session, usually through a session identifier stored in a cookie.

Sessions can hold values such as a signed-in user ID or a temporary workflow choice. Do not store a user's password, full payment details, or large uploaded files in session data.

## Read and write session values

CodeIgniter provides a session service:

```php
$session = session();
$session->set('user_id', 42);

$userId = $session->get('user_id');
```

Remove a value when it is no longer needed:

```php
$session->remove('user_id');
```

Destroy the session during a complete sign-out flow:

```php
session()->destroy();
```

An authentication flow must verify credentials before setting the user ID. On login, rotate the session identifier using the framework's supported session regeneration behavior to reduce session-fixation risk. On logout, clear authentication state and invalidate the session as appropriate.

## Use flash data for one-time messages

Flash data is temporary session data intended for the next request:

```php
return redirect()->to('/courses')
    ->with('message', 'Course created.');
```

Display it after the redirect:

```php
<?php if (session()->getFlashdata('message')): ?>
    <p role="status"><?= esc(session()->getFlashdata('message')) ?></p>
<?php endif; ?>
```

Depending on how the view reads flash data, retrieve it once into a local variable to avoid reading it twice:

```php
<?php $message = session()->getFlashdata('message'); ?>
<?php if ($message): ?>
    <p role="status"><?= esc($message) ?></p>
<?php endif; ?>
```

Flash messages should be short and non-sensitive. Escape them because message content may eventually include values derived from user input.

## Protect session data

Configure secure cookie settings for the environment, including HTTPS-only cookies in production, appropriate same-site behavior, and a sensible lifetime. Keep application session settings private and consistent across server instances if the app runs on more than one machine.

Do not trust a session value just because it exists. For a protected operation, verify the account is still valid and check authorization for the requested resource.

## Exercise 1: Store a user identifier

After a successful login, which kind of value is suitable to store in the session: the user ID or the user's password?

### Answer

Store the user ID or another minimal identifier. Never store the user's password in the session.

## Exercise 2: Choose flash data

A course was saved and you want to show “Course created” on the next page only. Which session feature fits?

### Answer

Use flash data, for example `with('message', 'Course created.')` on the redirect.

## Exercise 3: Is session presence authorization?

The session contains `user_id = 42`. Does that alone prove user 42 may delete course 7?

### Answer

No. Check the course record's ownership or permission rules before deleting it.

## Coding challenge: Add a temporary success notice

Write a controller redirect that sets a one-time message and a view snippet that displays it safely.

### Solution

Controller:

```php
return redirect()->to('/courses')
    ->with('message', 'The course was saved.');
```

View:

```php
<?php $message = session()->getFlashdata('message'); ?>
<?php if ($message): ?>
    <p role="status"><?= esc($message) ?></p>
<?php endif; ?>
```

The status role makes the update available to assistive technology. The message is temporary, and `esc()` prevents it from being interpreted as HTML.

## Key takeaways

- Sessions preserve a small amount of state between requests.
- Store minimal identifiers, not passwords or large sensitive data.
- Flash data is useful for one-time messages after redirects.
- Session state does not replace per-resource authorization checks.
