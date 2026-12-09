# Chapter 013 - Pass Route Parameters and Add Constraints

## Put variable values in a route

Many pages represent one item from a collection. A course page might use `/courses/24`, where `24` is the course ID. A route placeholder lets one route handle many IDs:

```php
$routes->get('courses/(:num)', 'Courses::show/$1');
```

`(:num)` matches a numeric path segment. `$1` passes the first captured segment to the controller method.

```php
namespace App\Controllers;

class Courses extends BaseController
{
    public function show(string $id): string
    {
        return 'Requested course ID: ' . esc($id);
    }
}
```

Controller arguments arrive from a URL, so treat them as untrusted input. A route constraint can narrow the shape of a value, but the controller or model still needs to verify that the record exists and that the current user is allowed to view it.

## Common placeholders

CodeIgniter provides placeholders for common path values. Common examples include:

- `(:num)` for a numeric segment.
- `(:alpha)` for letters.
- `(:alphanum)` for letters and numbers.
- `(:segment)` for a single path segment that does not include a slash.
- `(:any)` for one or more remaining path segments, depending on route placement.

Use the narrowest useful placeholder. A broad match can accidentally capture paths intended for another route. Route order and matching behavior should be checked in the application's route table.

## Add more than one parameter

```php
$routes->get('courses/(:num)/lessons/(:num)', 'Lessons::show/$1/$2');
```

The first capture is the course ID and the second is the lesson ID:

```php
public function show(string $courseId, string $lessonId): string
{
    return 'Course ' . esc($courseId) . ', lesson ' . esc($lessonId);
}
```

Validate the relationship too. A lesson with ID `5` may exist but belong to a different course. Looking up the lesson through the selected course helps ensure the URL describes a valid pair.

## Slugs and IDs

A route can use a human-readable slug such as `/courses/php-basics`:

```php
$routes->get('courses/(:segment)', 'Courses::bySlug/$1');
```

The application should still look up the slug in the data store and return a not-found response when it is unknown. Slugs are identifiers for lookup, not secret access tokens.

## Exercise 1: Identify a captured value

For `courses/(:num)` and the path `/courses/42`, what value is captured?

### Answer

The route captures `42` as the first route parameter.

## Exercise 2: Choose a placeholder

Which placeholder is a better fit for a numeric database ID: `(:num)` or `(:any)`?

### Answer

Use `(:num)` because it expresses the expected shape more narrowly.

## Exercise 3: Is a slug private?

Can an application treat `/documents/annual-report` as protected merely because the slug is hard to guess?

### Answer

No. A route value does not prove permission. The application must authenticate the user when required and check authorization before returning the document.

## Coding challenge: Add a course slug route

Create a GET route for `/courses/php-basics` that calls `Courses::bySlug()` with the captured value. Show a controller method that handles an unknown course without printing user input as HTML.

### Solution

Route:

```php
$routes->get('courses/(:segment)', 'Courses::bySlug/$1');
```

Controller outline:

```php
public function bySlug(string $slug)
{
    $course = $this->courseModel->where('slug', $slug)->first();

    if ($course === null) {
        return $this->response->setStatusCode(404)
            ->setBody(view('errors/html/error_404'));
    }

    return view('courses/show', ['course' => $course]);
}
```

The model lookup must use the framework's query tools rather than concatenating the slug into SQL. The view should escape values it prints. The controller should also enforce any access policy before displaying a private course.

## Key takeaways

- Route placeholders let one route handle many resources.
- Prefer narrow constraints such as `(:num)` when they fit the data.
- Route values remain untrusted input and must be checked.
- A valid ID or slug does not prove that a user has permission to view an item.
