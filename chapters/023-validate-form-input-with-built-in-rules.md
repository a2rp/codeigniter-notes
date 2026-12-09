# Chapter 023 - Validate Form Input with Built-In Rules

## Why validation belongs on the server

Validation checks whether submitted data meets the application's rules. A browser can provide helpful checks, but a caller can bypass browser controls and send a request directly. Validate on the server before saving, emailing, or using input in another operation.

Validation is different from escaping. Validation decides whether a value is acceptable. Escaping encodes a value for a specific output context. Many applications need both.

## Use controller validation

CodeIgniter controllers can validate request data with rule definitions:

```php
$rules = [
    'title' => 'required|min_length[3]|max_length[120]',
    'email' => 'required|valid_email',
    'lesson_count' => 'required|integer|greater_than[0]',
];

if (! $this->validate($rules)) {
    return view('courses/new', [
        'validation' => $this->validator,
    ]);
}
```

Each key is a submitted field name. The rule string uses `|` to combine checks. In this example, the title must be present and within a length range, the email must be present and valid, and the lesson count must be an integer greater than zero.

After validation succeeds, read the submitted fields and persist only the values your application needs:

```php
$data = [
    'title' => trim((string) $this->request->getPost('title')),
    'email' => trim((string) $this->request->getPost('email')),
    'lesson_count' => (int) $this->request->getPost('lesson_count'),
];
```

For a complete app, use a model's allowed-field rules and authorization checks too. Validation alone does not determine whether a user may create or edit a record.

## Optional fields

An optional description can be empty but still have a maximum length:

```php
'description' => 'permit_empty|max_length[500]',
```

Choose rules that describe the actual product policy. Do not reject useful input without a reason, and do not accept values the application cannot safely handle.

## Show validation errors

Pass the validator to the view and display messages near the form. The form helper provides functions for showing error lists, or the view can display a specific field's message. Escape error text when rendering it. Keep the message useful but do not expose internal database or exception details.

## Exercise 1: Choose a rule

Which rule can verify that a required value looks like an email address?

### Answer

Use `required|valid_email`. The `required` rule checks that a value is supplied; `valid_email` checks its email shape.

## Exercise 2: Allow a blank optional field

Write a rule that allows an empty description but limits a provided value to 500 characters.

### Answer

```text
permit_empty|max_length[500]
```

## Exercise 3: Can validation grant access?

The submitted `course_id` is a valid integer. Does that prove the current user may edit that course?

### Answer

No. Integer validation checks the value's shape, not permission. The application must load the course and verify the user's access before updating it.

## Coding challenge: Validate a new lesson

Create rules for a required title from 3 to 100 characters, an optional description up to 400 characters, and a required positive integer lesson position.

### Solution

```php
$rules = [
    'title' => 'required|min_length[3]|max_length[100]',
    'description' => 'permit_empty|max_length[400]',
    'position' => 'required|integer|greater_than[0]',
];

if (! $this->validate($rules)) {
    return view('lessons/new', [
        'validation' => $this->validator,
    ]);
}

$lesson = [
    'title' => trim((string) $this->request->getPost('title')),
    'description' => trim((string) $this->request->getPost('description')),
    'position' => (int) $this->request->getPost('position'),
];
```

Only save after the validation check succeeds. The controller should also verify that the user may add a lesson to the selected course.

## Key takeaways

- Validate on the server before using submitted data.
- Combine rules to describe required fields, formats, and ranges.
- Use `permit_empty` for optional values that still have constraints.
- Validation checks input shape and rules; authorization checks permission.
