# Chapter 003 - Understand MVC and the Request-Response Lifecycle

## The MVC idea

MVC means **Model, View, Controller**. It is a way to organize an application by responsibility:

- A **Model** works with application data and rules around that data.
- A **View** presents data, often as HTML.
- A **Controller** coordinates one kind of request and selects a response.

MVC is not a rule that every page needs exactly one of each class. A simple static page may not need a model. The goal is to keep data access, request coordination, and presentation understandable.

## Follow one request

Suppose a browser requests `GET /courses`. A typical CodeIgniter flow is:

1. The web server directs the request to the application's public entry point.
2. CodeIgniter creates a request object and loads application configuration.
3. The router matches the HTTP method and URI to a route.
4. The matching controller method runs.
5. The controller calls a model if data is needed.
6. The controller passes data to a view or creates another response.
7. CodeIgniter sends the response, including status, headers, and body.

```text
GET /courses
  -> route
  -> Courses controller
  -> Course model (if data is needed)
  -> courses/list view
  -> HTTP 200 response containing HTML
```

The browser receives the response body and displays it. A response may instead be a redirect, JSON, a download, or an error page.

## A small MVC example

Route:

```php
// app/Config/Routes.php
$routes->get('/courses', 'Courses::index');
```

Controller:

```php
// app/Controllers/Courses.php
namespace App\Controllers;

class Courses extends BaseController
{
    public function index(): string
    {
        $courses = [
            ['title' => 'PHP Basics', 'lessons' => 12],
            ['title' => 'Web Fundamentals', 'lessons' => 8],
        ];

        return view('courses/index', ['courses' => $courses]);
    }
}
```

View:

```php
<!-- app/Views/courses/index.php -->
<h1>Courses</h1>

<ul>
    <?php foreach ($courses as $course): ?>
        <li>
            <?= esc($course['title']) ?>
            (<?= esc((string) $course['lessons']) ?> lessons)
        </li>
    <?php endforeach; ?>
</ul>
```

The example uses a PHP array instead of a database so that the request flow is easy to see. Later, the controller can get `$courses` from a model without changing the view's presentation job.

## The request contains more than a URL

An HTTP request includes a method such as `GET` or `POST`, a URI, headers, and possibly a body. A `GET` request often reads a page. A `POST` request often submits data. The method matters because two requests to the same path may have different purposes.

For example, `GET /courses/new` can show a form, while `POST /courses` can validate and save the submitted course. Do not assume that a URL by itself describes the full operation.

## The response has three useful parts

- **Status code:** tells the client the broad result, such as success, redirect, not found, or validation failure.
- **Headers:** carry extra details, such as content type or cache rules.
- **Body:** contains HTML, JSON, file bytes, or another response payload.

A page that exists commonly returns status `200`. A missing page commonly returns `404`. A successful form submission often redirects so refreshing the browser does not submit the form again.

## Exercise 1: Identify the MVC pieces

The route matches `/courses`, a controller asks for course records, a model queries the database, and a view draws a list. Identify the model, view, and controller in this description.

### Answer

- Model: the component that queries the database for course records.
- View: the component that draws the list.
- Controller: the component that coordinates the request and passes data to the view.

## Exercise 2: Choose the HTTP method

A learner opens a course list without changing data. Should the browser normally use `GET` or `POST`?

### Answer

Use `GET` because the request reads a page and does not submit a change.

## Exercise 3: Choose a response code

The requested course ID does not exist. What status code should the application usually return?

### Answer

Return `404 Not Found` because the requested resource is not available at that address. The application can render a friendly not-found page as the response body.

## Coding challenge: Build a course list flow

Create an explicit route, controller method, and view that display two course titles. Escape each course title in the view.

### Solution

Route:

```php
$routes->get('/courses', 'Courses::index');
```

Controller:

```php
namespace App\Controllers;

class Courses extends BaseController
{
    public function index(): string
    {
        $courses = ['PHP Basics', 'Web Fundamentals'];

        return view('courses/index', ['courses' => $courses]);
    }
}
```

View:

```php
<h1>Courses</h1>
<ul>
    <?php foreach ($courses as $course): ?>
        <li><?= esc($course) ?></li>
    <?php endforeach; ?>
</ul>
```

The browser request matches the route, the controller prepares the data, and the view renders it. In a later chapter, a model will provide the course list.

## Key takeaways

- MVC separates data work, request coordination, and presentation.
- Routes select code based on the HTTP method and URI.
- Requests contain method, path, headers, and sometimes a body.
- Responses contain a status, headers, and a body.
