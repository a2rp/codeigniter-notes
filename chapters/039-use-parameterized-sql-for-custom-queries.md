# Chapter 039 - Use Parameterized SQL for Custom Queries

## Keep values separate from SQL structure

When a query needs custom SQL, pass values through query bindings instead of joining user input into the SQL string. Bindings keep the SQL structure separate from the data and help prevent SQL injection.

Unsafe pattern:

```php
$sql = "SELECT * FROM courses WHERE slug = '" . $slug . "'";
$course = $db->query($sql)->getRowArray();
```

If `$slug` contains SQL syntax, the query can behave differently than intended. Do not use raw concatenation for user-controlled values.

Safer pattern:

```php
$course = $db->query(
    'SELECT id, title, slug FROM courses WHERE slug = ?',
    [$slug]
)->getRowArray();
```

The placeholder represents a value. The database layer safely handles the value as data.

## Bind multiple values

```php
$rows = $db->query(
    'SELECT id, title FROM courses WHERE status = ? AND category_id = ? ORDER BY title ASC LIMIT 10',
    ['published', $categoryId]
)->getResultArray();
```

Use one binding for each value placeholder in the order they appear. Validate values for the application's rules as well. Parameterization protects query structure; it does not verify that a category exists or that a user may access it.

## Identifiers are not ordinary values

Placeholders are for values, not table names, column names, or SQL keywords. If a user chooses a sort column, map the choice to an allowlisted identifier:

```php
$sortMap = [
    'title' => 'title',
    'newest' => 'created_at',
];

$sort = $sortMap[$this->request->getGet('sort')] ?? 'title';
$sql = 'SELECT id, title FROM courses ORDER BY ' . $sort . ' ASC LIMIT 20';
$rows = $db->query($sql)->getResultArray();
```

The identifier is safe here because it comes only from the fixed map, not directly from the request.

## Use Query Builder when possible

For ordinary filtering, ordering, inserts, and updates, Query Builder is often clearer. Raw SQL is useful for complex queries, vendor-specific features, or operations that are awkward to express with the builder. Use bindings whenever raw SQL contains external values.

## Exercise 1: Identify the vulnerable operation

What is the problem with placing `$_GET['q']` directly inside an SQL string?

### Answer

The user controls the value and may alter the query structure. Pass the value through a binding or Query Builder instead.

## Exercise 2: Bind the category

How can a query safely filter by a category ID supplied in a request?

### Answer

Use an SQL placeholder such as `WHERE category_id = ?` and pass the validated category ID in the binding array.

## Exercise 3: Bind a column name?

Can `ORDER BY ?` safely select a dynamic column in the same way as a data value?

### Answer

No. Column names are SQL structure, not values. Select from an allowlist and use the chosen known identifier in the query.

## Coding challenge: Find a published course by slug

Write a bound query that selects the ID and title of a published course by slug and returns one row.

### Solution

```php
$course = $db->query(
    'SELECT id, title FROM courses WHERE slug = ? AND status = ? LIMIT 1',
    [$slug, 'published']
)->getRowArray();

if ($course === null) {
    throw \CodeIgniter\Exceptions\PageNotFoundException::forPageNotFound();
}
```

The slug is treated as a value, not executable SQL. The application still needs to decide whether the requester may view the course.

## Key takeaways

- Keep external values out of SQL string concatenation.
- Use query bindings or Query Builder for values.
- Allowlist dynamic table or column choices because placeholders do not bind identifiers.
- Parameterized queries do not replace input validation or authorization.
