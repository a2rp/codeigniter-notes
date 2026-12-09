# Chapter 046 - Validate API Input and Report Useful Errors

## Validate data at the boundary

Every API input is untrusted, even when it comes from your own front end. Validate type, presence, length, format, and allowed values before database writes. Validation prevents confusing data and helps protect the application.

CodeIgniter's validation service can check submitted data against rules:

```php
$rules = [
    'title' => 'required|min_length[3]|max_length[120]',
    'email' => 'required|valid_email',
];

if (! $this->validateData($input, $rules)) {
    return $this->response->setStatusCode(422)->setJSON([
        'error' => [
            'code' => 'validation_failed',
            'message' => 'One or more fields are invalid.',
            'fields' => $this->validator->getErrors(),
        ],
    ]);
}
```

Here `$input` should be a trusted array built from the request body. Check the exact validation helper behavior for the CodeIgniter version configured in the project.

## Validate JSON structure and business rules

JSON can be syntactically valid but still contain wrong values. Ensure the decoded body is an object/array, distinguish absent fields from empty values when needed, and validate business conditions such as a date range or unique email.

```php
$input = $this->request->getJSON(true);
if (! is_array($input)) {
    return $this->response->setStatusCode(400)->setJSON([
        'error' => ['code' => 'invalid_json', 'message' => 'Send a valid JSON object.'],
    ]);
}
```

Do not reveal whether a private account exists or return database exception text. Give clients a safe message; store useful details in protected logs.

## Use consistent field errors

```json
{
  "error": {
    "code": "validation_failed",
    "message": "One or more fields are invalid.",
    "fields": {
      "title": "The title field is required."
    }
  }
}
```

Keep error keys stable so a client can display messages beside the correct input. Avoid returning raw input values, stack traces, SQL, or server paths.

## Exercise 1: Validate a number

An endpoint accepts `quantity`. What should you check before saving it?

### Answer

Check it is present if required, is a valid integer, and is within a reasonable business range such as 1 through the available stock. Reject negative values and unexpected arrays or strings.

## Exercise 2: Select an error code

The JSON body cannot be parsed. Is a field validation response the best description?

### Answer

No. Return a client error such as `400 Bad Request` with a safe code like `invalid_json`. Use `422` when the body can be processed but its values fail validation.

## Exercise 3: Safe diagnostics

Should a response include a database exception message to help the caller debug?

### Answer

No. It may expose query details or internal data. Log the exception securely and return a generic message and optional request ID.

## Coding challenge: Validate a signup payload

Accept `name` and `email`. Require a name from 2 to 80 characters and a valid email. Return a stable JSON error if invalid.

### Solution

```php
$input = $this->request->getJSON(true) ?? [];
$rules = [
    'name' => 'required|min_length[2]|max_length[80]',
    'email' => 'required|valid_email|max_length[254]',
];

if (! $this->validateData($input, $rules)) {
    return $this->response->setStatusCode(422)->setJSON([
        'error' => [
            'code' => 'validation_failed',
            'message' => 'Check the submitted fields.',
            'fields' => $this->validator->getErrors(),
        ],
    ]);
}

return $this->response->setJSON(['data' => ['valid' => true]]);
```

For a real endpoint, continue by persisting only explicitly allowed fields and handling duplicate email according to the application's privacy policy.

## Key takeaways

- Validate all data at the server boundary.
- Separate malformed JSON from valid JSON with invalid values.
- Return stable, safe errors and keep technical diagnostics in protected logs.
