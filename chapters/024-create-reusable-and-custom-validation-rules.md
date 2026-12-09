# Chapter 024 - Create Reusable and Custom Validation Rules

## When a custom rule helps

Built-in rules cover common checks such as required fields, lengths, numeric ranges, and email format. A custom rule is useful when the application has a reusable requirement that built-in rules do not express clearly. Examples include a course slug format, a school-specific code, or a value that must be in an application-controlled list.

Keep custom validation focused. A validation rule should answer whether a value meets a rule. It should not secretly send email, change a database record, or perform another side effect.

## Create a rule class

Create `app/Validation/CourseRules.php`:

```php
<?php

namespace App\Validation;

class CourseRules
{
    public function valid_course_slug(mixed $value): bool
    {
        if (! is_string($value)) {
            return false;
        }

        return preg_match('/^[a-z0-9]+(?:-[a-z0-9]+)*$/', $value) === 1;
    }
}
```

This rule accepts lowercase letters and digits separated by single hyphens. It rejects spaces, uppercase letters, leading or trailing hyphens, and repeated hyphens. Test the exact behavior the application needs.

## Register the rule set

Add the class to the rule-set list in `app/Config/Validation.php`:

```php
public array $ruleSets = [
    \CodeIgniter\Validation\StrictRules\Rules::class,
    \CodeIgniter\Validation\StrictRules\FormatRules::class,
    \CodeIgniter\Validation\StrictRules\FileRules::class,
    \CodeIgniter\Validation\StrictRules\CreditCardRules::class,
    \App\Validation\CourseRules::class,
];
```

Preserve the rule sets already present in your generated configuration. Add the custom class; do not accidentally remove the framework's default rules.

Then use the rule in a controller or model:

```php
$rules = [
    'slug' => 'required|valid_course_slug',
];

if (! $this->validate($rules)) {
    return view('courses/new', ['validation' => $this->validator]);
}
```

Use an understandable error message. A learner should know which format to enter, such as “Use lowercase letters and numbers separated by single hyphens.”

## Test positive and negative cases

For `valid_course_slug`, test values such as:

```text
php-basics       valid
course-101       valid
-php             invalid
php--basics      invalid
PHP-Basics       invalid
php basics       invalid
```

Testing only one valid value is not enough. Boundary and invalid examples show whether the rule matches the intended policy.

## Exercise 1: Choose a custom rule

When might an application create a custom rule for a course code?

### Answer

When a course code must follow a rule that built-in validators do not express clearly, such as a fixed prefix and a set number of digits. The rule should describe the input format and avoid side effects.

## Exercise 2: Find a side effect

Should a custom validation rule send a welcome email whenever an email address is valid?

### Answer

No. Validation can run more than once and should not cause side effects. Send the email only after the application has successfully accepted and saved the relevant operation.

## Exercise 3: Test an invalid slug

Should `php--basics` pass the rule above?

### Answer

No. The expression allows one hyphen between groups, but not two consecutive hyphens.

## Coding challenge: Validate a lesson code

Create a custom rule that accepts codes made of exactly three uppercase letters, a hyphen, and three digits. Show how to register and use it.

### Solution

Rule class method:

```php
public function valid_lesson_code(mixed $value): bool
{
    return is_string($value)
        && preg_match('/^[A-Z]{3}-[0-9]{3}$/', $value) === 1;
}
```

Register the rule class in `app/Config/Validation.php` using the same `ruleSets` pattern shown above, then validate:

```php
$rules = [
    'code' => 'required|valid_lesson_code',
];
```

Examples: `WEB-101` is valid; `web-101`, `WEB101`, and `WE-101` are invalid. Add tests for both accepted and rejected values before relying on the rule.

## Key takeaways

- Use custom rules for reusable application-specific checks.
- Register a rule class in the validation configuration and preserve built-in rule sets.
- Keep validation deterministic and free of side effects.
- Test valid, invalid, and boundary examples.
