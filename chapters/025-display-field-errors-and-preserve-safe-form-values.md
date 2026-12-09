# Chapter 025 - Display Field Errors and Preserve Safe Form Values

## Help learners fix an invalid form

Validation prevents incorrect data from being saved, but the learner also needs to understand what to fix. Show a clear summary and a specific message next to each field. Keep messages short, polite, and connected to the input.

After a controller validation failure, pass the validator to the view:

```php
if (! $this->validate($rules)) {
    return view('courses/new', [
        'validation' => $this->validator,
    ]);
}
```

The view can show a field error:

```php
<?php if (isset($validation) && $validation->hasError('title')): ?>
    <p class="error" id="title-error">
        <?= esc($validation->getError('title')) ?>
    </p>
<?php endif; ?>
```

Connect the message to the field for assistive technology:

```php
<input
    id="title"
    name="title"
    type="text"
    aria-describedby="title-error"
    value="<?= esc(old('title')) ?>"
>
```

If there is no error, do not point `aria-describedby` at a missing element. In a polished view, add the attribute only when the error exists.

## Preserve values carefully

After a failed submission, `old('title')` can repopulate a non-sensitive text field. Escape it for the HTML attribute context. Never repopulate passwords, one-time codes, payment details, or other sensitive values.

```php
<textarea name="description"><?= esc(old('description')) ?></textarea>
```

For a select menu, compare the old value against known options. Do not trust the submitted value to create a new option or raw HTML.

## Make a summary accessible

For a form with several errors, show an error summary near the top of the form. Include a short heading such as “Check these fields,” then list the messages and, where useful, links to the fields. Do not rely on color alone; include text and a visible focus state.

## Exercise 1: Escape old input

Should a view print `old('title')` directly into a `value` attribute?

### Answer

No. Use `esc(old('title'))` so input is encoded for HTML output.

## Exercise 2: Preserve a password

Should the password field use `old('password')` after a failed form submission?

### Answer

No. Do not repopulate password fields. Ask the user to enter the password again.

## Exercise 3: Improve an error

Which is more useful: “Invalid input” or “Enter a course title between 3 and 120 characters”?

### Answer

The second message is more useful because it explains how to correct the value.

## Coding challenge: Show a safe title error

Create a title field that redisplays a safe previous value and shows an escaped field error only when one exists.

### Solution

```php
<?php $titleError = isset($validation) ? $validation->getError('title') : null; ?>

<label for="title">Course title</label>
<input
    id="title"
    name="title"
    type="text"
    value="<?= esc(old('title')) ?>"
    <?= $titleError ? 'aria-describedby="title-error" aria-invalid="true"' : '' ?>
>
<?php if ($titleError): ?>
    <p class="error" id="title-error"><?= esc($titleError) ?></p>
<?php endif; ?>
```

For a larger form, build the conditional attributes carefully or use a small view helper. Keep the error text accessible and do not insert raw user input into it.

## Key takeaways

- Show clear field-level errors and a useful error summary.
- Escape old values before redisplaying them.
- Never repopulate passwords or other sensitive values.
- Connect errors to fields and do not communicate state by color alone.
