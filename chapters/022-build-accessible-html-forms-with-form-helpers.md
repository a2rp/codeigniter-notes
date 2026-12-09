# Chapter 022 - Build Accessible HTML Forms with Form Helpers

## Give every field a clear label

Forms collect information from people. A usable form explains what each field means, identifies required input, and provides clear error messages. Connect a `<label>` to its control with matching `for` and `id` values.

```html
<label for="title">Course title</label>
<input id="title" name="title" type="text" required>
```

The `name` attribute is important because it becomes the submitted field name. The `id` connects the visible label to the field. Do not rely on placeholder text as the only label; it disappears as a user types.

## Use a form helper

Load the `form` helper or configure it for the application. Then create a form:

```php
<?= form_open('courses') ?>
    <label for="title">Course title</label>
    <input
        id="title"
        name="title"
        type="text"
        value="<?= esc(old('title')) ?>"
        required
    >

    <label for="description">Description</label>
    <textarea id="description" name="description"><?= esc(old('description')) ?></textarea>

    <button type="submit">Create course</button>
<?= form_close() ?>
```

The helper creates form markup and may integrate with configured CSRF protection. Confirm the application's CSRF settings and inspect the generated form during development. A hidden token is not a replacement for authentication or authorization.

## Use the right input types

Use input types that help browsers and assistive technologies understand the data:

```html
<input name="email" type="email" autocomplete="email">
<input name="start_date" type="date">
<input name="lesson_count" type="number" min="1" max="100">
```

Browser validation improves the experience but can be bypassed. The server must repeat important validation before saving data.

## Show errors clearly

When validation fails, show errors close to the fields and keep values that are safe to redisplay. Escape previous values and error text when placing them in HTML. Use a text description such as “Enter a valid email address,” not only a red border or icon.

Make the first invalid field easy to find. For long forms, show a concise summary at the top and specific messages next to each field.

## Exercise 1: Connect a label

What should the `for` value on a label match?

### Answer

It should match the form control's `id`. For example, `<label for="email">` should be paired with an input whose `id="email"`.

## Exercise 2: Is browser validation enough?

If a number input has `min="1"`, can the server assume a submitted value is at least one?

### Answer

No. A client can bypass browser checks and send any value. The server must validate the value before using it.

## Exercise 3: Why keep a `name` attribute?

What role does `name="title"` play when the form is submitted?

### Answer

The `name` identifies the submitted value so the server can read it as the `title` field.

## Coding challenge: Build an accessible course form

Create a form with a required course title and optional description. Use labels, POST submission, safe old values, and a submit button.

### Solution

```php
<?= form_open('courses') ?>
    <div>
        <label for="title">Course title</label>
        <input
            id="title"
            name="title"
            type="text"
            value="<?= esc(old('title')) ?>"
            required
        >
    </div>

    <div>
        <label for="description">Description (optional)</label>
        <textarea id="description" name="description"><?= esc(old('description')) ?></textarea>
    </div>

    <button type="submit">Create course</button>
<?= form_close() ?>
```

The route should accept POST and the controller must validate both fields. A successful submission should save through the data layer and redirect to a useful page.

## Key takeaways

- Connect labels and controls with matching `for` and `id` values.
- Use meaningful `name` attributes and suitable input types.
- Client-side checks help users but do not replace server validation.
- Keep errors understandable and escape values when redisplaying them.
