# Chapter 040 - Combine Tables with Joins and Relationships

## Why split data into related tables

A course list may include a category. Storing the category name on every course repeats the same value and can lead to inconsistent edits. A relational design stores categories separately and puts a `category_id` on each course row.

```text
categories
  id | name
   1 | Programming

courses
  id | title      | category_id
  12 | PHP Basics | 1
```

The `category_id` links a course to its category. A foreign-key constraint can help the database reject a course whose category does not exist.

## Join related rows

A join combines columns from related tables in one query:

```php
$courses = db_connect()->table('courses')
    ->select('courses.id, courses.title, categories.name AS category_name')
    ->join('categories', 'categories.id = courses.category_id', 'left')
    ->where('courses.status', 'published')
    ->orderBy('courses.title', 'ASC')
    ->get(20)
    ->getResultArray();
```

The `LEFT` join keeps a course in the result even if it has no matching category. An inner join would return only courses with a matching category. Choose based on the product behavior you need.

## Avoid ambiguous column names

Both tables may have an `id` or `created_at` column. Use qualified names such as `courses.id` and `categories.id`, and use aliases when the returned field needs a clearer name such as `category_name`.

## Model relationships and query boundaries

CodeIgniter models provide table operations; your application still decides how to represent related records. A model method can return a course with its category, or a service can assemble data from multiple models. Keep the returned shape consistent for views and APIs.

Avoid loading every course and then performing a separate query for each category. One join or a batched lookup can reduce repeated database calls.

## Exercise 1: Identify the foreign key

If each course belongs to one category, which field commonly links the course row to the category row?

### Answer

`courses.category_id` points to `categories.id`.

## Exercise 2: Choose a join

You want every course to appear, even when its category is missing. Which join type is a better fit: inner or left?

### Answer

Use a left join from courses to categories so the course remains in the result even without a matching category row.

## Exercise 3: Fix an ambiguous field

Both tables contain `id`. Why might selecting only `id` be confusing?

### Answer

The query or result may not clearly identify which table's ID is intended. Qualify it as `courses.id` or `categories.id` and give aliases when useful.

## Coding challenge: Show courses with category names

Write a query that returns up to 15 published courses with their category names, sorted by newest first. Keep courses without a category.

### Solution

```php
$rows = db_connect()->table('courses')
    ->select('courses.id, courses.title, categories.name AS category_name')
    ->join('categories', 'categories.id = courses.category_id', 'left')
    ->where('courses.status', 'published')
    ->orderBy('courses.created_at', 'DESC')
    ->get(15)
    ->getResultArray();
```

The view should handle a missing `category_name` gracefully, for example by displaying “Uncategorized.” Add indexes for frequently joined or filtered columns after measuring the application's query patterns.

## Key takeaways

- Related tables reduce duplicated data and support consistent relationships.
- Joins combine related rows in one query.
- Qualify columns and use aliases to make result fields clear.
- Choose inner or left joins based on whether unmatched rows should remain.
