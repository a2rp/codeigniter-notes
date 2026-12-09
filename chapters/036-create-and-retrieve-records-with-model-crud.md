# Chapter 036 - Create and Retrieve Records with Model CRUD

## CRUD is a common data pattern

CRUD stands for **Create, Read, Update, Delete**. Many application features manage a collection of records, such as courses or lessons. CodeIgniter models provide methods for common operations, while the controller validates and authorizes each request.

## Create a record

```php
$courseModel = new \App\Models\CourseModel();

$courseModel->insert([
    'title' => 'PHP Basics',
    'slug' => 'php-basics',
    'status' => 'draft',
]);

$newId = $courseModel->getInsertID();
```

Model validation and allowed fields can protect the persistence layer, but the application should also validate the request and check whether the signed-in user may create a course.

## Retrieve one or many records

Retrieve by primary key:

```php
$course = $courseModel->find($id);

if ($course === null) {
    throw \CodeIgniter\Exceptions\PageNotFoundException::forPageNotFound();
}
```

Retrieve a limited list:

```php
$courses = $courseModel
    ->where('status', 'published')
    ->orderBy('title', 'ASC')
    ->findAll(20);
```

Use a condition and a limit rather than loading every row from a large table. For a public course list, return only fields the page needs and apply visibility rules in the query.

## Return the result through a view

```php
return view('courses/index', [
    'courses' => $courses,
]);
```

The view should escape dynamic values and show an empty state when the list contains no records. Never assume a record exists simply because its ID was in the URL.

## Avoid N+1 queries

If a page displays 20 courses and performs another database query for each course's category, it can make many queries. When data belongs together, consider a join, a relationship lookup, or a batched query. Measure first, then choose a clear data-loading strategy.

## Exercise 1: Read one record

Which model method is commonly used to retrieve a record by primary key?

### Answer

Use `find($id)`.

## Exercise 2: Limit a list

Why is `findAll(20)` safer for a growing list than `findAll()` with no limit?

### Answer

The limit bounds the number of rows loaded for one request. Large libraries should use pagination or another bounded query rather than returning every record.

## Exercise 3: Missing record

What should a page do when `find($id)` returns no course?

### Answer

Return a not-found response, commonly through the framework's page-not-found handling, rather than showing a blank or unrelated course.

## Coding challenge: Create and list courses

Write a controller outline that creates a course and another action that lists up to 20 published courses ordered by title.

### Solution

```php
use App\Models\CourseModel;

class Courses extends BaseController
{
    public function index(): string
    {
        $model = new CourseModel();
        $courses = $model->where('status', 'published')
            ->orderBy('title', 'ASC')
            ->findAll(20);

        return view('courses/index', ['courses' => $courses]);
    }

    public function create()
    {
        $model = new CourseModel();
        $model->insert([
            'title' => 'PHP Basics',
            'slug' => 'php-basics',
            'status' => 'draft',
        ]);

        return redirect()->to('/courses');
    }
}
```

The create action uses fixed sample data only to demonstrate the model call. A real action must read request values, validate them, check authorization, and handle a failed insert before redirecting.

## Key takeaways

- CRUD operations manage records through create, read, update, and delete flows.
- Use model methods such as `insert()`, `find()`, and bounded `findAll()`.
- Check for missing records and apply visibility rules.
- Avoid unbounded record lists and repeated per-row queries.
