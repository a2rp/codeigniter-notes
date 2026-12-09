# Chapter 051 - Send Email and Manage Delivery Failures

## Email is an application workflow

Applications send messages for events such as password resets, receipts, and notifications. Separate the decision to send a message from the transport provider. This makes templates easier to test and providers easier to change.

CodeIgniter includes an Email class that can be configured through application settings. A basic illustrative flow:

```php
$email = service('email');
$email->setTo($recipient);
$email->setFrom('notifications@example.test', 'Course Desk');
$email->setSubject('Your course receipt');
$email->setMessage(view('emails/receipt', ['name' => $name, 'course' => $course]));

if (! $email->send()) {
    log_message('error', 'Receipt email could not be queued for delivery.');
}
```

Configure SMTP or the chosen transport outside source code. Keep credentials in environment-specific secrets. A successful send call may mean the provider accepted the message, not that it reached the inbox.

## Build safe templates

Escape values that come from users before inserting them into HTML. Prefer the framework's view escaping features and a consistent template. Do not concatenate untrusted input into raw markup. For plain text messages, provide a useful fallback.

```php
<p>Hello <?= esc($name) ?>,</p>
<p>Your enrollment for <?= esc($courseTitle) ?> is ready.</p>
```

Use verified recipient addresses and clear subjects. Avoid sending sensitive data such as passwords. A password reset email should contain a short-lived reset flow, not the user's existing password.

## Delivery and failure handling

For important or high-volume messages, queue a job and retry transient failures with limits. Avoid sending duplicate messages when a user refreshes a page; use idempotency or record notification state. Log message IDs and outcomes where safe, never full credentials or sensitive message bodies.

## Exercise 1: Email password

Should an application email a user's current password after they forget it?

### Answer

No. Passwords must not be retrievable or sent. Use a time-limited password-reset process.

## Exercise 2: Escaping template values

Why escape a name before placing it inside an HTML email?

### Answer

The name may contain markup or script-like text. Escaping treats it as text and prevents it from being interpreted as HTML.

## Exercise 3: Send outcome

Does a successful provider handoff guarantee that a person read the email?

### Answer

No. It only indicates that the application/provider accepted the message for delivery. Delivery can still fail or go to spam.

## Coding challenge: Build a welcome message

Create an HTML view that greets a user's name safely and mentions a course title.

### Solution

```php
<!-- app/Views/emails/welcome.php -->
<h1>Welcome, <?= esc($name) ?>!</h1>
<p>You can now begin <?= esc($courseTitle) ?>.</p>
```

Pass the two values from a controller or notification service, configure delivery through protected environment settings, and log failures without exposing secrets.

## Key takeaways

- Keep email content, transport configuration, and business decisions separate.
- Escape dynamic template values and never email passwords.
- Treat delivery as a process that can fail or be delayed.
