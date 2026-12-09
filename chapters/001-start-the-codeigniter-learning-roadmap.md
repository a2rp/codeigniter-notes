# Chapter 001 - Start the CodeIgniter Learning Roadmap

## What you will learn

This course teaches you how to build a small PHP web application with CodeIgniter. You will begin with the shape of a web request, then learn how routes, controllers, views, validation, and models work together. Later chapters add databases, APIs, login flows, testing, security, and deployment.

CodeIgniter is a framework: a set of ready-made tools and conventions that helps an application handle common jobs. A framework does not write the application for you. You still decide what the application should do and how its data should be organized.

## A request from start to finish

Imagine a learner opens `/courses/php`. The browser sends an HTTP request to the application. CodeIgniter matches the URL to a route, calls a controller method, and the controller asks a model for course data. The controller passes that data to a view, and the application returns HTML as an HTTP response.

```text
Browser request: GET /courses/php
        |
        v
Route chooses CoursesController::show("php")
        |
        v
Controller asks CourseModel for the course
        |
        v
View turns course data into HTML
        |
        v
Browser receives an HTTP response
```

The pieces have separate jobs:

- **Route:** connects a URL and HTTP method to application code.
- **Controller:** coordinates a request and decides what response to return.
- **Model:** reads or changes application data.
- **View:** formats data for a person, usually as HTML.
- **Response:** the status, headers, and body sent back to the browser.

This separation makes it easier to change a page without rewriting database logic. For example, a course page can use the same course model while showing a different view on a phone-sized screen.

## A tiny PHP example before the framework

This plain PHP function illustrates the idea of turning data into a response:

```php
<?php

$course = [
    'title' => 'PHP Basics',
    'lessons' => 12,
];

function courseSummary(array $course): string
{
    return $course['title'] . ' has ' . $course['lessons'] . ' lessons.';
}

echo courseSummary($course);
```

Output:

```text
PHP Basics has 12 lessons.
```

This is useful for a small script. A web application also needs to decide which URL was requested, validate user input, access a database, handle errors, and return the correct status. A framework gives those tasks a consistent home.

## What this course assumes

You will get more from the code examples if you can read simple PHP variables, arrays, functions, and classes. You do not need to memorize every PHP feature before starting. The important habit is to read the input, follow the data through each layer, and check the response.

We will use CodeIgniter 4 and its application structure. Framework APIs can vary across releases, so keep the version used by your project in mind when you adapt an example.

## A safe practice routine

1. Keep a small practice application for experiments.
2. Use sample data rather than personal or production data.
3. Type each example yourself, run it, and change one value.
4. Try the exercise before reading its answer.
5. Keep passwords and API keys out of source files that may be shared.
6. When an example changes a database, test it with disposable data first.

## Exercise 1: Put the request steps in order

Arrange these steps: render a view, match the route, receive the browser request, return a response.

### Answer

1. Receive the browser request.
2. Match the route.
3. Render a view.
4. Return a response.

## Exercise 2: Choose the right part

A page needs to look up a course in a database. Which part should perform the data lookup: route, controller, model, or view?

### Answer

The **model** should handle the data lookup. The controller can call the model and pass the result to a view. The route selects the controller, while the view displays the result.

## Exercise 3: Spot the mixed responsibilities

A view contains database connection code, runs a query, and prints the result. Name one reason to improve this design.

### Example answer

The view is doing data access and presentation at once. Moving the query into a model and passing the returned data through the controller makes the view easier to read and the query easier to reuse and test.

## Coding challenge: Summarize a course

Write a PHP function that accepts a course array with `title` and `lessons`, then returns a sentence such as `HTML Basics has 8 lessons.` Handle a missing title or lesson count with sensible defaults.

### Solution

```php
<?php

function summarizeCourse(array $course): string
{
    $title = $course['title'] ?? 'Untitled course';
    $lessons = $course['lessons'] ?? 0;

    return $title . ' has ' . $lessons . ' lessons.';
}

echo summarizeCourse([
    'title' => 'HTML Basics',
    'lessons' => 8,
]);
```

Output:

```text
HTML Basics has 8 lessons.
```

The null-coalescing operator `??` uses the value on its left when that key exists and is not `null`; otherwise it uses the default on its right.

## Key takeaways

- A framework provides a structured way to handle common application work.
- A request normally travels through a route, controller, model when needed, and view.
- Each part is easier to maintain when it has one clear responsibility.
- Learn by running small examples and changing them safely.
