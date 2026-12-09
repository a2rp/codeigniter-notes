# Chapter 038 - Build Queries with the Query Builder

## What the Query Builder does

The Query Builder provides methods for selecting, filtering, sorting, inserting, and updating rows. It helps keep database operations readable and safely handles many value-escaping details when used correctly.

## Select only the fields you need

```php
$db = db_connect();

$courses = $db->table('courses')
    ->select('id, title, slug')
    ->where('status', 'published')
    ->orderBy('title', 'ASC')
    ->get(20)
    ->getResultArray();
```

The query returns up to 20 published courses. Selecting only needed fields can reduce the amount of data retrieved. The limit avoids loading an unbounded collection; use pagination when users need to browse more records.

## Filter with several conditions

```php
$results = $db->table('courses')
    ->where('status', 'published')
    ->where('category_id', $categoryId)
    ->orderBy('created_at', 'DESC')
    ->get(10)
    ->getResultArray();
```

Pass values to builder methods instead of concatenating them into SQL. This keeps user-controlled values from becoming part of the SQL syntax.

## Insert and update

```php
$db->table('courses')->insert([
    'title' => 'PHP Basics',
    'slug' => 'php-basics',
    'status' => 'draft',
]);
```

Update selected rows:

```php
$db->table('courses')
    ->where('id', $courseId)
    ->update(['status' => 'published']);
```

Always include a condition for an update intended for one record. Without a `where` clause, an update may affect many rows.

## Dynamic column names need an allowlist

Query values can be escaped, but column names and sort directions are part of the query structure. Do not take a column name directly from the request:

```php
$sortChoices = [
    'title' => 'title',
    'newest' => 'created_at',
];

$requestedSort = $this->request->getGet('sort');
$sortColumn = $sortChoices[$requestedSort] ?? 'title';
$courses = $db->table('courses')->orderBy($sortColumn, 'ASC')->get(20)->getResultArray();
```

The request selects from a fixed set of known columns. The same idea applies to sort direction and filter options.

## Exercise 1: Select a subset

Why might `select('id, title')` be preferable to `select('*')` for a public course card?

### Answer

The card only needs an ID and title, so selecting those fields avoids fetching unrelated values such as internal notes or large descriptions.

## Exercise 2: Find the update risk

What is risky about running `update(['status' => 'archived'])` without a `where` condition?

### Answer

It may update every row in the table. Add a condition that selects the intended record or set of records.

## Exercise 3: Choose a safe sort

Should the application pass a raw `sort` query string directly as an SQL column name?

### Answer

No. Map the requested choice to an allowlisted column name.

## Coding challenge: Search published courses

Build a query that lists up to 10 published courses in a selected category, showing only ID and title, sorted newest first.

### Solution

```php
$courses = db_connect()->table('courses')
    ->select('id, title')
    ->where('status', 'published')
    ->where('category_id', $categoryId)
    ->orderBy('created_at', 'DESC')
    ->get(10)
    ->getResultArray();
```

Validate that `$categoryId` is a valid identifier and apply the user's visibility rules before returning results. Use pagination if the interface needs to browse beyond the first 10.

## Key takeaways

- Query Builder methods make database operations readable.
- Pass values to builder methods rather than concatenating SQL strings.
- Limit result sets and select only required columns.
- Allowlist dynamic identifiers such as sort columns and directions.
