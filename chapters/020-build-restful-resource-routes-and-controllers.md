# Chapter 020 - Build RESTful Resource Routes and Controllers

## Treat a collection as a resource

REST-style APIs organize URLs around resources such as courses, lessons, or products. The HTTP method describes the operation. A course collection can use `/courses`, while one course can use `/courses/42`.

| Method | Path | Common purpose |
| --- | --- | --- |
| GET | `/courses` | List courses |
| POST | `/courses` | Create a course |
| GET | `/courses/42` | Read course 42 |
| PUT or PATCH | `/courses/42` | Replace or update course 42 |
| DELETE | `/courses/42` | Delete course 42 |

Use the method and path consistently. Avoid designing an API with a different verb-like URL for every action when a resource and method describe the operation clearly.

## Define resource routes

CodeIgniter can define resource routes for a controller:

```php
$routes->resource('courses');
```

Resource routing maps standard HTTP methods and paths to conventional controller actions. You can also define routes explicitly when you want to control exactly which operations are available:

```php
$routes->get('api/courses', 'Api\Courses::index');
$routes->post('api/courses', 'Api\Courses::create');
$routes->get('api/courses/(:num)', 'Api\Courses::show/$1');
```

Inspect the actual generated route list with `php spark routes`. Generated actions and configuration can vary based on the framework version and route options, so verify the project output rather than guessing.

## A resource controller shape

```php
namespace App\Controllers\Api;

use CodeIgniter\RESTful\ResourceController;

class Courses extends ResourceController
{
    protected $modelName = 'App\Models\CourseModel';
    protected $format = 'json';

    public function index()
    {
        return $this->respond($this->model->findAll());
    }

    public function show($id = null)
    {
        $course = $this->model->find($id);

        if ($course === null) {
            return $this->failNotFound('Course not found');
        }

        return $this->respond($course);
    }
}
```

This is a teaching shape. A production API also needs input validation, authorization, field filtering, pagination, and consistent handling for unexpected failures. Do not assume that a resource controller automatically applies your application's access policy.

## Keep API and browser responses distinct

A browser form may redirect to an HTML page after saving. An API normally returns a JSON body and a status code. Decide what the client expects and keep the response shape consistent. Do not return HTML error pages to a client that expects JSON without a deliberate content-negotiation rule.

## Exercise 1: Match a request

Which method and path would you use to read course `42`?

### Answer

Use `GET /courses/42`.

## Exercise 2: Create a course

Which method and path are a common REST-style choice for creating a course?

### Answer

Use `POST /courses` with the course fields in the request body.

## Exercise 3: Inspect generated routes

What can you run to see whether the resource route generated the expected paths and controller targets?

### Answer

Run `php spark routes` from the project root.

## Coding challenge: Design a course API map

Write a simple API map for listing courses, creating a course, reading one course, updating one course, and deleting one course. Include the method, path, and purpose.

### Solution

```text
GET     /api/courses       List courses
POST    /api/courses       Create a course
GET     /api/courses/42    Read course 42
PATCH   /api/courses/42    Update selected fields on course 42
DELETE  /api/courses/42    Delete course 42
```

Every operation must validate its input and check authorization. The update and delete actions should confirm that the course exists and that the current user may change it.

## Key takeaways

- REST-style APIs use resource paths and HTTP methods to describe operations.
- Resource routes can generate conventional actions; inspect the resulting route table.
- Resource controllers do not replace validation, authorization, or safe error handling.
- Keep API responses consistent and machine-readable.
