# Chapter 014 - Build Controllers and Controller Methods

## What a controller does

A controller receives the route's request and coordinates the work needed to return a response. It can read request values, call a model or service, choose a view, return JSON, or redirect. A controller should not become a place for every database query and every business rule in the application.

In CodeIgniter, application controllers are normally placed under `app/Controllers/`, use the `App\Controllers` namespace, and extend `BaseController` or one of your own controller classes.

```php
<?php

namespace App\Controllers;

class Pages extends BaseController
{
    public function about(): string
    {
        return view('pages/about');
    }
}
```

The route can point to the method:

```php
$routes->get('about', 'Pages::about');
```

## Keep methods focused

One method should handle one clear request action. An `index()` method might show a list, `show($id)` might show one record, `new()` might display a form, and `create()` might validate and save the submitted data. These names are conventions, not magic requirements; the route determines which method is called.

For example, a controller can prepare view data:

```php
public function index(): string
{
    $courses = [
        ['title' => 'PHP Basics'],
        ['title' => 'Web Fundamentals'],
    ];

    return view('courses/index', ['courses' => $courses]);
}
```

The view handles HTML formatting. When the list comes from a database, call a model and pass the returned records to the same view.

## Return different kinds of responses

Render a view:

```php
return view('pages/help');
```

Redirect after a successful form submission:

```php
return redirect()->to('/courses');
```

Return JSON:

```php
return $this->response->setJSON([
    'ok' => true,
    'count' => 2,
]);
```

For a missing record, return a not-found response instead of pretending it exists:

```php
return $this->response->setStatusCode(404);
```

Choose the response based on what the client requested. A browser page may need HTML, while an API endpoint should return a predictable JSON shape.

## Read request input carefully

Request values are controlled by the client. A controller should validate them and should not assume that a form field exists or has the expected type. The request and validation chapters show safe ways to read and check input.

Also check authorization before returning or changing private data. A controller method is reachable because of a route; that fact alone does not mean every visitor may use it.

## Exercise 1: Pick a controller action

Which method name is a clear choice for displaying one course identified by an ID: `index()` or `show($id)`?

### Answer

`show($id)` clearly describes a request for one course. The route should pass the ID, and the method should check that the record exists and that access is allowed.

## Exercise 2: Choose the response

A user submits a form successfully in a browser. What response pattern helps avoid repeating the submission when the user refreshes the result page?

### Answer

Redirect to a result or list page after saving. This is the Post/Redirect/Get pattern. The application should store a brief success message if it needs to show feedback after the redirect.

## Exercise 3: Find the responsibility problem

A controller method contains 80 lines of HTML markup. Which part should normally render that markup?

### Answer

A view should render the HTML. The controller should prepare the needed data and pass it to the view.

## Coding challenge: Build a simple pages controller

Create a `Pages` controller with an `about()` action that passes a title and message to a view. The route should be explicit.

### Solution

Route:

```php
$routes->get('about', 'Pages::about');
```

Controller:

```php
namespace App\Controllers;

class Pages extends BaseController
{
    public function about(): string
    {
        return view('pages/about', [
            'title' => 'About this learning app',
            'message' => 'Short lessons help learners practice one idea at a time.',
        ]);
    }
}
```

View at `app/Views/pages/about.php`:

```php
<h1><?= esc($title) ?></h1>
<p><?= esc($message) ?></p>
```

Escaping is important when displaying data, even when the first example uses text written by the developer. Future data may come from a form or database.

## Key takeaways

- Controllers coordinate requests and select responses.
- Keep each controller action focused on one request.
- Use views for HTML and models for data access.
- Validate input and check authorization before protected changes.
