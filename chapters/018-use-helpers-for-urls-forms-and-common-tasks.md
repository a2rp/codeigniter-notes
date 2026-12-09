# Chapter 018 - Use Helpers for URLs, Forms, and Common Tasks

## What a helper is

A helper is a collection of related functions for a common task. CodeIgniter includes helpers for URLs, forms, HTML, text, files, dates, and other areas. A helper function can make a routine operation more readable, but it does not remove the need to understand what the function does.

## Load a helper

Load a helper when you need it:

```php
helper('url');

$homeUrl = site_url('/');
$assetUrl = base_url('assets/site.css');
```

For helpers used throughout the application, you can configure them in the base controller. For example:

```php
protected $helpers = ['url', 'form'];
```

If a function is undefined, check that the correct helper is loaded and that its name is spelled correctly.

## Create URLs consistently

Use URL helpers instead of manually typing the application's host and path into every view. This makes it easier to work when the base URL changes between environments.

```php
<a href="<?= esc(site_url('courses')) ?>">Courses</a>
<link rel="stylesheet" href="<?= esc(base_url('assets/site.css')) ?>">
```

`site_url()` is commonly used for application routes, while `base_url()` is used for paths such as assets. Use the function that matches the URL you intend to generate and the configuration of the project.

## Form helpers

The form helper includes functions for generating common form markup:

```php
<?= form_open('courses') ?>
    <label for="title">Course title</label>
    <input id="title" name="title" type="text" value="<?= esc(old('title')) ?>">
    <button type="submit">Save course</button>
<?= form_close() ?>
```

`old()` can repopulate a previous value after validation fails. Show the value in an escaped HTML attribute. Form helper behavior, including CSRF integration, depends on the application's configuration; verify that the form emits the protections your project requires.

## Escape output separately

URL generation does not make every value safe to print in HTML. Escape a generated URL when placing it into an HTML attribute, and escape text values in HTML text context:

```php
<a href="<?= esc(site_url('courses')) ?>"><?= esc($linkLabel) ?></a>
```

If a value is embedded in JavaScript, CSS, or another context, HTML escaping alone may not be the right encoding. Use the appropriate safe output strategy for that context.

## Exercise 1: Load the URL helper

Which helper should be loaded to use `site_url()`?

### Answer

Load the `url` helper with `helper('url')` or configure it as a helper for the application.

## Exercise 2: Preserve a form value

What function can help show a previously submitted value after validation fails?

### Answer

Use `old('field_name')`, and escape the result before placing it in an HTML value attribute.

## Exercise 3: Fix a hard-coded asset URL

Why might `href="http://localhost:8080/assets/site.css"` be a poor reusable value?

### Answer

The host and port may change across environments. Generate the asset URL from the configured base URL with `base_url('assets/site.css')`, then escape it for the HTML attribute.

## Coding challenge: Build a safe form link and field

Create a link to the course list and a form field that preserves the old course title after a validation error.

### Solution

```php
<a href="<?= esc(site_url('courses')) ?>">Back to courses</a>

<label for="title">Course title</label>
<input
    id="title"
    name="title"
    type="text"
    value="<?= esc(old('title')) ?>"
>
```

The `url` helper must be loaded for `site_url()`. The form helper's `old()` function provides the previous value, and `esc()` protects the HTML attribute context.

## Key takeaways

- Helpers provide related utility functions for common tasks.
- Load helpers explicitly or configure frequently used helpers centrally.
- Generate URLs from project configuration instead of hard-coding a host.
- Escape values for the output context even when using helper functions.
