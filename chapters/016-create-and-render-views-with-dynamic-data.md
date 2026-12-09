# Chapter 016 - Create and Render Views with Dynamic Data

## A view turns data into a page

A view is a template that presents information. It can contain HTML and small PHP expressions for displaying values or repeating a section. Put application views under `app/Views/` and load them from a controller with `view()`.

```php
return view('pages/about');
```

The view name is relative to `app/Views/` and normally does not include the `.php` extension. The expression above loads `app/Views/pages/about.php`.

## Pass data to a view

The controller can pass an associative array of values:

```php
public function show(): string
{
    return view('courses/show', [
        'title' => 'PHP Basics',
        'lessonCount' => 12,
    ]);
}
```

The view can use those values:

```php
<h1><?= esc($title) ?></h1>
<p>This course has <?= esc((string) $lessonCount) ?> lessons.</p>
```

The second argument can be an array returned by a model or assembled by the controller. Use descriptive keys so the view's data needs are easy to recognize.

## Show a list

```php
<ul>
    <?php foreach ($courses as $course): ?>
        <li>
            <a href="<?= esc(site_url('courses/' . $course['id'])) ?>">
                <?= esc($course['title']) ?>
            </a>
        </li>
    <?php endforeach; ?>
</ul>
```

For conditional output, use a simple condition:

```php
<?php if (count($courses) === 0): ?>
    <p>No courses are available yet.</p>
<?php else: ?>
    <p><?= count($courses) ?> courses are available.</p>
<?php endif; ?>
```

Use `esc()` when outputting text that may come from a user or database. HTML escaping helps prevent a value from being interpreted as markup or script. Avoid printing untrusted data with raw PHP output.

## Keep views focused on presentation

A view may loop over a list and show an empty state. It should not contain database queries or decide whether a user has permission to edit a record. The controller and application services should make those decisions before rendering.

Keep logic in a view small. If a condition becomes hard to understand, prepare a clear value in the controller or a presentation helper and let the template display it.

## Exercise 1: Pass a value

How do you pass a value named `subtitle` with the text `Course catalog` to a view named `courses/index`?

### Answer

```php
return view('courses/index', ['subtitle' => 'Course catalog']);
```

## Exercise 2: Escape a course title

What should a view use when displaying a course title that may have been entered by a user?

### Answer

Use `esc($course['title'])` in the HTML text context.

## Exercise 3: Add an empty state

What should a course list display when the array is empty?

### Example answer

Display a helpful message such as `No courses are available yet.` and show the course list only when there are items.

## Coding challenge: Render a course catalog

Create a controller action and view that render two courses with title and lesson count. Escape displayed values and include an empty state.

### Solution

Controller:

```php
public function index(): string
{
    $courses = [
        ['title' => 'PHP Basics', 'lessons' => 12],
        ['title' => 'Web Fundamentals', 'lessons' => 8],
    ];

    return view('courses/index', ['courses' => $courses]);
}
```

View:

```php
<h1>Course catalog</h1>
<?php if ($courses === []): ?>
    <p>No courses are available yet.</p>
<?php else: ?>
    <ul>
        <?php foreach ($courses as $course): ?>
            <li>
                <?= esc($course['title']) ?>:
                <?= esc((string) $course['lessons']) ?> lessons
            </li>
        <?php endforeach; ?>
    </ul>
<?php endif; ?>
```

The controller prepares the data and the view formats it. When the data comes from the database, the same view can be reused.

## Key takeaways

- Views are templates stored under `app/Views/`.
- Pass named data from the controller as the second argument to `view()`.
- Escape output, especially values originating from a user or database.
- Keep database work and authorization decisions out of templates.
