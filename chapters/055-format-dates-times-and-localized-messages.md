# Chapter 055 - Format Dates, Times, and Localized Messages

## Store a clear time, display a local time

An instant should have an unambiguous timezone. A common approach is to store timestamps in UTC, then convert for display in the user's chosen timezone. Keep date-only values such as a birthday distinct from timestamps representing an instant.

CodeIgniter's Time class supports date and timezone handling:

```php
use CodeIgniter\I18n\Time;

$createdAt = Time::parse('2026-12-09 10:30:00', 'UTC');
$displayTime = $createdAt->setTimezone('Asia/Kolkata');
echo esc($displayTime->toLocalizedString('MMM d, yyyy h:mm a'));
```

Use the correct timezone for the stored source value. Do not assume that a server's local timezone matches every user's timezone.

## Validate and format dates

Parse user input according to an explicit expected format and reject invalid values. Do not concatenate date strings into SQL; use query builder bindings or model methods. Use localized formats in the user interface, while keeping machine-readable API timestamps consistent, such as ISO 8601 with an offset.

```php
$date = Time::createFromFormat('yyyy-MM-dd', $inputDate, 'UTC');
if ($date === false) {
    // Return a validation error.
}
```

Confirm the parsing method and accepted format for the installed framework version. Avoid ambiguous dates such as `03/04/2026` unless the expected locale is clear.

## Localize messages

Keep user-facing messages in language files and use language keys rather than scattering translated strings throughout controllers. CodeIgniter language files can organize messages by locale. Choose the locale from trusted application/user settings, not an arbitrary path from the request.

## Exercise 1: Timestamp storage

If a user in another timezone reads an event time, why is a UTC timestamp useful?

### Answer

UTC gives one unambiguous instant that can be converted into the viewer's timezone. The display can differ while the event instant stays the same.

## Exercise 2: Ambiguous date

Does `04/05/2026` mean April 5 or May 4?

### Answer

It depends on the locale convention. Use an explicit format or an unambiguous representation such as `2026-05-04`.

## Exercise 3: Translation lookup

Why use a message key such as `errors.required` instead of embedding “This field is required” in every controller?

### Answer

One key can be translated consistently and changed in one place, and controllers remain focused on application flow.

## Coding challenge: Format an event for a learner

Convert a UTC event timestamp to the learner's timezone and output a readable date, while keeping the source instant unchanged.

### Solution

```php
use CodeIgniter\I18n\Time;

$eventUtc = Time::parse($event['starts_at'], 'UTC');
$learnerTime = $eventUtc->setTimezone($learner->timezone);
$label = $learnerTime->toLocalizedString('EEE, MMM d, yyyy h:mm a');
```

Validate the learner's timezone against supported timezone identifiers and use a safe default if the stored preference is invalid.

## Key takeaways

- Distinguish date-only values from timestamps.
- Store instants consistently and convert for display.
- Use explicit formats and language files for localized text.
