# Chapter 072 - Secure Output, Input, Sessions, and Database Access

## Security is a set of layers

Validate input on the server, escape output for its destination, authorize access to each resource, and use safe database APIs. No single filter or helper replaces the other controls.

### Input and output

Validate type, length, format, and allowed values. For HTML views, escape dynamic values:

```php
<h1><?= esc($course['title']) ?></h1>
```

For URLs, JavaScript, CSS, or JSON, use encoding appropriate to that context. HTML escaping is not universal encoding.

### Database access

Use model/query-builder methods or parameterized queries. Do not concatenate user input into SQL:

```php
$row = $db->table('courses')->where('id', $id)->get()->getRowArray();
```

Validate identifiers and allowlist sort columns. Binding values prevents SQL syntax injection, while allowlists are still needed for SQL identifiers that cannot be bound.

### Sessions and CSRF

Use framework session and CSRF features with secure cookie settings appropriate to the deployment. Regenerate session identifiers after authentication or privilege changes. CSRF protection helps defend browser cookie-authenticated state-changing requests; it does not authenticate users or stop every cross-site attack.

## Exercise 1: HTML rendering

Why should a title entered by a user be escaped before rendering in a page?

### Answer

To prevent it from being interpreted as markup or script in the HTML context.

## Exercise 2: Sorting input

Can a request value `sort=title; DROP...` safely become a query-builder column name without validation?

### Answer

No. SQL identifiers need an allowlist of permitted columns; bind parameters apply to values, not column names.

## Exercise 3: CSRF role

Does a CSRF token prove a caller has permission to delete a record?

### Answer

No. CSRF protection helps establish that a browser request originated through the expected flow. Authentication and authorization still must be checked.

## Coding challenge: Safe course search

Build a course title search using a query builder, escape the result in a view, and only allow sorting by title or creation date.

### Solution

```php
$term = trim((string) $this->request->getGet('q'));
$sortOptions = ['title', 'created_at'];
$sort = (string) $this->request->getGet('sort');
$sort = in_array($sort, $sortOptions, true) ? $sort : 'title';

$courses = $this->courseModel
    ->like('title', $term)
    ->orderBy($sort, 'ASC')
    ->paginate(20);
```

In the view use `<?= esc($course['title']) ?>`. Also enforce visibility and ownership rules before returning private records.

## Key takeaways

- Validate input and escape output for its exact context.
- Use parameterized database operations and allowlist identifiers.
- Combine session/CSRF protections with authentication and authorization.
