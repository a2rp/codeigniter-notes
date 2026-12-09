# Chapter 004 - Review the PHP Knowledge Needed for CodeIgniter

## Why this PHP review matters

CodeIgniter applications are PHP applications. Routes, controllers, models, and views are PHP files, so understanding a few everyday PHP building blocks makes framework code much easier to follow. This chapter is a quick review, not a complete PHP course.

## Variables and values

PHP variables begin with `$`. A variable stores a value that can be used later.

```php
$courseName = 'PHP Basics';
$lessonCount = 12;
$isPublished = true;

echo $courseName . ' has ' . $lessonCount . ' lessons.';
```

The dot `.` joins strings. Use meaningful names such as `$lessonCount` instead of unclear names such as `$x`.

## Arrays

An indexed array stores values in order:

```php
$topics = ['routes', 'controllers', 'views'];
echo $topics[0]; // routes
```

An associative array stores values under named keys. Controllers often pass associative arrays to views:

```php
$course = [
    'title' => 'PHP Basics',
    'lessons' => 12,
];

echo $course['title'];
```

Arrays can contain other arrays:

```php
$courses = [
    ['title' => 'PHP Basics', 'lessons' => 12],
    ['title' => 'HTML Basics', 'lessons' => 8],
];

foreach ($courses as $course) {
    echo $course['title'] . PHP_EOL;
}
```

## Conditions and loops

Use `if` to choose what happens based on a condition:

```php
if ($lessonCount > 0) {
    echo 'The course has lessons.';
} else {
    echo 'The course is empty.';
}
```

Use `foreach` to work through each item in a collection:

```php
foreach ($topics as $topic) {
    echo strtoupper($topic) . PHP_EOL;
}
```

Conditions are useful for display choices, but never rely on a view condition to enforce security. Authorization belongs in application logic before protected data is changed or returned.

## Functions, types, and defaults

Functions package a reusable operation:

```php
function lessonLabel(int $count): string
{
    return $count . ' lessons';
}

echo lessonLabel(12);
```

The parameter type `int` states what the function expects. The return type `string` states what it gives back. Defaults can make optional inputs clear:

```php
function greeting(string $name = 'learner'): string
{
    return 'Welcome, ' . $name . '!';
}
```

## Classes and objects

PHP classes describe objects that combine data and behavior:

```php
class CourseLabel
{
    public function make(string $title, int $lessons): string
    {
        return $title . ' (' . $lessons . ' lessons)';
    }
}

$labeler = new CourseLabel();
echo $labeler->make('PHP Basics', 12);
```

CodeIgniter controllers and models are classes. The framework creates or obtains these classes as part of handling an application request.

## Include files safely

Composer's autoloader loads application classes based on namespace and class name. In normal CodeIgniter application code, prefer the autoloader rather than manually including class files with `include` or `require`. This keeps class loading consistent.

## Exercise 1: Read an associative array

Given `$user = ['name' => 'Asha', 'active' => true];`, which expression reads the user's name?

### Answer

`$user['name']` returns `Asha`.

## Exercise 2: Choose a loop

You have an array of 5 course titles and want to print every title. Which loop is a clear fit?

### Answer

Use `foreach`, because it visits each value in the array without needing to manage an index manually.

## Exercise 3: Add a safe default

What does `$title = $data['title'] ?? 'Untitled';` do when `title` is missing or `null`?

### Answer

It assigns the string `Untitled` to `$title`. If `title` has a non-null value, that value is used instead.

## Coding challenge: Count published lessons

Write a function that accepts an array of lesson records, counts only records whose `published` value is `true`, and returns an integer. Use this input to check it:

```php
$lessons = [
    ['title' => 'Intro', 'published' => true],
    ['title' => 'Routes', 'published' => false],
    ['title' => 'Views', 'published' => true],
];
```

### Solution

```php
function countPublishedLessons(array $lessons): int
{
    $count = 0;

    foreach ($lessons as $lesson) {
        if (($lesson['published'] ?? false) === true) {
            $count++;
        }
    }

    return $count;
}

echo countPublishedLessons($lessons); // 2
```

The null-coalescing default treats a missing `published` key as unpublished. The strict comparison `=== true` accepts the boolean value rather than a loosely matching value such as the string `'1'`.

## Key takeaways

- CodeIgniter code uses ordinary PHP variables, arrays, conditions, loops, functions, and classes.
- Associative arrays are common for named data and view variables.
- Types and clear names make functions easier to understand.
- Autoloading keeps application classes organized.
