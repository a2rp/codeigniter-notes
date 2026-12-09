# Chapter 002 - Understand CodeIgniter and the Role of a PHP Framework

## What a framework gives you

A web application repeatedly performs jobs such as reading a URL, checking the HTTP method, validating input, loading data, and producing a response. You could write those jobs from scratch for every project. A framework provides reusable tools and conventions so that your application code can focus on its own rules.

CodeIgniter is a PHP web framework. It includes a request-and-response layer, route definitions, controllers, view rendering, database tools, validation, sessions, security features, a command-line utility, and testing support. You choose which features to use and write the rules specific to your product.

## Without a framework and with a framework

A tiny standalone PHP file can respond to one request:

```php
<?php

$path = parse_url($_SERVER['REQUEST_URI'], PHP_URL_PATH);

if ($path === '/hello') {
    echo 'Hello, learner!';
} else {
    http_response_code(404);
    echo 'Page not found';
}
```

This can be fine for a demonstration. As the application grows, the same file may accumulate URL matching, database access, input checks, and HTML. Framework tools let us divide those jobs. In CodeIgniter, a route can point to a controller method:

```php
// app/Config/Routes.php
$routes->get('/hello', 'Pages::hello');
```

```php
// app/Controllers/Pages.php
namespace App\Controllers;

class Pages extends BaseController
{
    public function hello(): string
    {
        return view('hello');
    }
}
```

```php
<!-- app/Views/hello.php -->
<h1>Hello, learner!</h1>
```

The route, controller, and view are separate files with clear responsibilities. CodeIgniter handles matching the route and rendering the returned view.

## Framework does not mean magic

The framework still follows ordinary programming rules. A controller method is PHP code. A route is configuration that maps a request to code. A model is an object that can work with data. If a page fails, inspect the request, route, method, data, and response one step at a time.

The framework also does not decide your business policy. If a shop allows only its owner to edit a product, your application must check ownership. A framework may provide filters or authentication tools, but you must configure them for the policy you need.

## When to use framework features

Use a route when a URL should be explicitly connected to a controller. Use a controller to coordinate the work of one request. Use a model for database operations. Use a view to format output. Use validation before accepting user-provided values. These conventions give the code a predictable place to live.

Avoid placing every decision in one controller method. A short controller can call a model, check the outcome, and choose a view or redirect. A view should not decide whether a user is allowed to delete a record.

## Exercise 1: Name the benefit

You have 40 pages. Each page needs to check the URL and parse form data. What benefit can a framework provide?

### Answer

The framework provides shared request handling, routing, and input tools. You can define each page's behavior without copying the same low-level URL and request code into 40 files.

## Exercise 2: What does a framework not decide for you?

Does installing CodeIgniter automatically decide which signed-in user owns each product?

### Answer

No. The application must enforce its ownership rule. Authentication can identify a user, but an authorization check must compare that user's identity with the product's owner before editing or deleting it.

## Exercise 3: Choose the right place

Where should each task normally go: map `/help` to code, query for a product, format product HTML?

### Answer

- Map `/help` to code: route.
- Query for a product: model.
- Format product HTML: view, using data passed by the controller.

## Coding challenge: Plan a help page

Create a simple plan for a `/help` page. Include a route, controller method, and view. The page does not need a database.

### Solution

Route:

```php
$routes->get('/help', 'Pages::help');
```

Controller:

```php
namespace App\Controllers;

class Pages extends BaseController
{
    public function help(): string
    {
        return view('pages/help', [
            'title' => 'Help',
            'message' => 'Choose a topic to get started.',
        ]);
    }
}
```

View at `app/Views/pages/help.php`:

```php
<h1><?= esc($title) ?></h1>
<p><?= esc($message) ?></p>
```

The `esc()` helper encodes output for HTML so that text is displayed as text rather than treated as markup.

## Key takeaways

- A framework supplies reusable web application tools and a consistent structure.
- CodeIgniter helps with requests, routes, controllers, views, data, validation, and more.
- Framework features do not replace application-specific rules such as ownership checks.
- Keep each task in the part of the application responsible for it.
