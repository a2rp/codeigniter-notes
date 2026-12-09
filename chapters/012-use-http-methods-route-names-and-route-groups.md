# Chapter 012 - Use HTTP Methods, Route Names, and Route Groups

## Select a method that fits the action

The HTTP method describes what the client wants to do. A few common methods are:

- `GET`: read or display information.
- `POST`: submit data to create a resource or perform an operation.
- `PUT` and `PATCH`: replace or partially update a resource, depending on the API design.
- `DELETE`: request removal of a resource.

Use the route method that matches the action. A link that displays a page should normally use GET. A form that saves a new course should use POST. Do not perform a destructive change simply because someone opened a URL in a browser.

```php
$routes->get('courses', 'Courses::index');
$routes->get('courses/new', 'Courses::new');
$routes->post('courses', 'Courses::create');
$routes->patch('courses/(:num)', 'Courses::update/$1');
$routes->delete('courses/(:num)', 'Courses::delete/$1');
```

The routes for update and delete receive a numeric course identifier. A normal HTML form may need a method override for methods beyond GET and POST; a later project can choose a consistent form or API approach.

## Give important routes names

Route names let application code refer to a route by a stable label rather than repeating a path in many places. CodeIgniter route options can assign a name:

```php
$routes->get('courses', 'Courses::index', ['as' => 'courses.list']);
```

Generate its URL in application code:

```php
$url = url_to('courses.list');
```

If the path changes later, code using the route name can continue to work once the route definition is updated. Route names should be unique and descriptive.

## Group routes that share a prefix or policy

Groups reduce repeated path prefixes and can apply shared options. For example, pages under `/admin` can share an `admin` prefix and a filter:

```php
$routes->group('admin', ['filter' => 'session'], static function ($routes) {
    $routes->get('dashboard', 'Admin\Dashboard::index');
    $routes->get('users', 'Admin\Users::index');
});
```

The paths become `/admin/dashboard` and `/admin/users`. The filter name must be configured in the application. It should check the appropriate session or authentication state. A group prefix alone does not secure those endpoints.

Groups can also share a namespace or other route options. Keep the group focused; avoid putting unrelated public pages and protected admin actions under the same policy.

## Exercise 1: Choose the method

What method should a course list page use? What method is suitable for submitting a new course form?

### Answer

Use GET for the course list and POST for the form submission.

## Exercise 2: Name a route

Assign the route name `account.profile` to the GET route that calls `Account::profile` at `account/profile`.

### Answer

```php
$routes->get('account/profile', 'Account::profile', ['as' => 'account.profile']);
```

## Exercise 3: Read a route group

If a route group prefix is `admin` and a route inside it is `reports`, what full path does the group create?

### Answer

The full path is `/admin/reports`.

## Coding challenge: Create a protected admin route group

Create a group under `/admin` with a shared `session` filter. Add routes for a dashboard and a user list.

### Solution

```php
$routes->group('admin', ['filter' => 'session'], static function ($routes) {
    $routes->get('dashboard', 'Admin\Dashboard::index');
    $routes->get('users', 'Admin\Users::index');
});
```

The filter must be registered in the application's filter configuration. The filter should reject or redirect requests without a valid signed-in session. The group organizes related routes; the filter provides the access check.

## Key takeaways

- HTTP methods separate reading from creating, updating, and deleting.
- Named routes help avoid hard-coded paths throughout the application.
- Groups can share a URL prefix and a configured filter.
- A route group is not secure unless its access policy is correctly configured and tested.
