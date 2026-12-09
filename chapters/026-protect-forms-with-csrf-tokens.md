# Chapter 026 - Protect Forms with CSRF Tokens

## What CSRF is

Cross-Site Request Forgery (CSRF) tricks a browser into sending an unwanted request to an application where the person is already signed in. Because the browser may attach its session cookie automatically, a forged request could try to change account settings or submit a purchase.

A CSRF token is a value the application places in a trusted form and checks when the form is submitted. A site that cannot read the token should not be able to create a valid form submission for that user's session.

## Enable the CSRF filter

In `app/Config/Filters.php`, enable the `csrf` filter for incoming requests. Preserve existing filters and add the CSRF filter to the appropriate global `before` list:

```php
public array $globals = [
    'before' => [
        'csrf',
    ],
    'after' => [],
];
```

Your generated configuration may already list other filters in these arrays. Keep them and add `csrf` instead of replacing unrelated settings. Check the filter alias in the same configuration file.

## Include the token in forms

When the CSRF filter is enabled, CodeIgniter's form helper can automatically include a hidden token in a form created with `form_open()`:

```php
<?= form_open('courses') ?>
    <label for="title">Course title</label>
    <input id="title" name="title" type="text">
    <button type="submit">Save</button>
<?= form_close() ?>
```

For a regular HTML form, include the field:

```php
<form action="<?= esc(site_url('courses')) ?>" method="post">
    <label for="title">Course title</label>
    <input id="title" name="title" type="text">
    <?= csrf_field() ?>
    <button type="submit">Save</button>
</form>
```

The page that displays a form may need the filter enabled so a token can be created. Test the real GET form page and the POST submission in your project.

## CSRF is one layer of protection

CSRF tokens do not prove that a user is authorized to edit a record. The controller still needs authentication and authorization checks. Tokens do not validate form values, encode HTML, or prevent SQL injection by themselves.

Use explicit HTTP verb routes and avoid routing patterns that can unexpectedly invoke a state-changing controller method. For APIs that authenticate in a different way, decide deliberately whether CSRF applies and configure the endpoint's authentication and protections appropriately. Do not create broad exceptions just to silence a failed request.

## Handle a failed token check

When a token is missing or invalid, the filter rejects the request. The user may need to reload the form to receive a fresh token. Do not disable CSRF protection globally as a quick fix for one integration problem; inspect the request method, token field or header, filter configuration, and session behavior.

## Exercise 1: Find the forged request risk

A signed-in user visits a malicious page that silently submits a money-transfer form to the banking site. What kind of attack is this?

### Answer

It is a CSRF attempt: the browser is being tricked into sending an unwanted authenticated request.

## Exercise 2: Does a token replace authorization?

A form contains a valid CSRF token. Does that prove the user owns the course being edited?

### Answer

No. The token helps verify the form submission's origin context. The server must still check that the signed-in user is allowed to edit that course.

## Exercise 3: A token is missing

A POST request is rejected for a missing token. Should the first fix be to turn off the global filter?

### Answer

No. Check that the filter is enabled as intended, the form page creates a token, the submitted form includes it, and the request uses the expected method. Keep the protection enabled while fixing the request flow.

## Coding challenge: Protect a create-course form

Write a route and form that use POST for course creation and include CSRF protection. State where the filter must be enabled.

### Solution

Route:

```php
$routes->post('courses', 'Courses::create');
```

Form:

```php
<form action="<?= esc(site_url('courses')) ?>" method="post">
    <label for="title">Course title</label>
    <input id="title" name="title" type="text" required>
    <?= csrf_field() ?>
    <button type="submit">Create course</button>
</form>
```

Enable the CSRF filter in `app/Config/Filters.php`, preserving the project's other filters. The controller must still validate the title and check whether the user may create a course.

## Key takeaways

- CSRF tokens help protect browser-authenticated state-changing requests.
- Enable the filter and include the token in submitted forms.
- A valid token does not replace validation, authentication, or authorization.
- Investigate token failures rather than disabling the filter globally.
