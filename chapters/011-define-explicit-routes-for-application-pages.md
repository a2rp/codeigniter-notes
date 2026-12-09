# Chapter 011 - Define Explicit Routes for Application Pages

## What a route does

A route connects an incoming HTTP method and URI to a controller and method. It gives your application a clear map of which requests it accepts. In CodeIgniter, application routes are commonly defined in `app/Config/Routes.php`.

For example, a browser request to `GET /about` can call the `about()` method on the `Pages` controller:

```php
$routes->get('about', 'Pages::about');
```

The route usually omits the leading slash in its path string. The browser still requests `/about`.

## Add routes for common pages

```php
$routes->get('/', 'Home::index');
$routes->get('about', 'Pages::about');
$routes->get('courses', 'Courses::index');
```

These routes handle page-reading requests. The route for `/` is the home page, and the others handle informational and course-list pages.

Routes can also connect a form submission to an action:

```php
$routes->get('courses/new', 'Courses::new');
$routes->post('courses', 'Courses::create');
```

The first route displays a form. The second receives submitted data. Later chapters cover validation and saving that data. Use the correct HTTP method so a request that changes data is not treated like an ordinary page read.

## Explicit routes make the map visible

CodeIgniter supports routing options, including different auto-routing modes. Explicit route definitions make the intended public endpoints visible in one place and help avoid accidentally exposing controller methods. Auto-routing behavior depends on configuration and framework version; do not assume that every controller method is reachable automatically.

List the routes registered by the project with:

```text
php spark routes
```

Read the output as a table of methods, paths, and controller targets. If a URL returns not found, verify that the method and URI match a registered route.

## Route paths should be understandable

Prefer clear paths such as `courses/new` or `courses/12` over paths that reveal internal file names. A URL is part of the application's interface: people may bookmark it, share it, or use it from another application.

Avoid using a route as an authorization check by itself. A hidden or difficult-to-guess path does not protect data. The controller or a filter must still verify that a user is allowed to perform the requested action.

## Exercise 1: Map a page

Write the route that maps `GET /contact` to `Contact::index`.

### Answer

```php
$routes->get('contact', 'Contact::index');
```

## Exercise 2: Separate reading from changing

You need one endpoint to show a new-course form and another to save its submission. Which HTTP methods and paths are a sensible starting point?

### Answer

Use `GET courses/new` to show the form and `POST courses` to submit it. The POST action should validate its input before saving anything.

## Exercise 3: Inspect a missing page

The route is written in `Routes.php`, but the page still returns not found. What should you check first?

### Answer

Run `php spark routes` and confirm the expected route is registered for the same HTTP method and URI. Also verify that the route file was edited in the active project and that the controller class and method names are correct.

## Coding challenge: Define a small page map

Create routes for a home page, a course list, and a course creation form. Only the form submission should use a method that changes data.

### Solution

```php
$routes->get('/', 'Home::index');
$routes->get('courses', 'Courses::index');
$routes->get('courses/new', 'Courses::new');
$routes->post('courses', 'Courses::create');
```

The GET routes display pages. The POST route handles the submitted form. The controller must still validate the form data and report errors safely.

## Key takeaways

- A route matches an HTTP method and URI to application code.
- Define page routes in the route configuration and inspect them with Spark.
- Use GET to read pages and a suitable non-GET method for changes.
- Routes do not replace authentication or authorization checks.
