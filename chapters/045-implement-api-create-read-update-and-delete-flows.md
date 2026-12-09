# Chapter 045 - Implement API Create, Read, Update, and Delete Flows

## CRUD in an API

CRUD means create, read, update, and delete. A CodeIgniter controller can connect HTTP routes to model operations, but it should validate data and return deliberate response codes and JSON shapes.

Example route sketch:

```php
$routes->get('api/books', 'Api\Books::index');
$routes->get('api/books/(:num)', 'Api\Books::show/$1');
$routes->post('api/books', 'Api\Books::create');
$routes->put('api/books/(:num)', 'Api\Books::replace/$1');
$routes->patch('api/books/(:num)', 'Api\Books::update/$1');
$routes->delete('api/books/(:num)', 'Api\Books::delete/$1');
```

Keep write routes behind the authentication and authorization checks appropriate to your application.

## Read a collection or one record

```php
public function index()
{
    return $this->response->setJSON([
        'data' => $this->bookModel->select('id, title, author')->findAll(20),
    ]);
}

public function show(int $id)
{
    $book = $this->bookModel->select('id, title, author')->find($id);

    if ($book === null) {
        return $this->response->setStatusCode(404)->setJSON([
            'error' => ['code' => 'book_not_found', 'message' => 'Book not found.'],
        ]);
    }

    return $this->response->setJSON(['data' => $book]);
}
```

Always bound collection size and expose only fields intended for the caller.

## Create and update

Read only expected input keys. Validate before saving; never mass-assign arbitrary request data.

```php
$input = $this->request->getJSON(true) ?? [];
$data = [
    'title' => trim((string) ($input['title'] ?? '')),
    'author' => trim((string) ($input['author'] ?? '')),
];

if ($data['title'] === '' || $data['author'] === '') {
    return $this->response->setStatusCode(422)->setJSON([
        'error' => ['code' => 'validation_failed', 'message' => 'Title and author are required.'],
    ]);
}

$id = $this->bookModel->insert($data, true);
return $this->response->setStatusCode(201)->setJSON([
    'data' => ['id' => (int) $id] + $data,
]);
```

For a real app, use the framework validation service and return field-level errors. PUT normally represents replacing the submitted resource; PATCH represents changing selected fields. Define and document which behavior your API supports.

## Delete safely

```php
if ($this->bookModel->find($id) === null) {
    return $this->response->setStatusCode(404)->setJSON([
        'error' => ['code' => 'book_not_found', 'message' => 'Book not found.'],
    ]);
}

$this->bookModel->delete($id);
return $this->response->setStatusCode(204);
```

A `204 No Content` response has no response body. Check ownership/permissions before deleting; existence alone is not authorization.

## Exercise 1: Create status

Which status is commonly returned after successfully creating a book?

### Answer

`201 Created`, often with a JSON representation or identifier for the new resource.

## Exercise 2: Avoid mass assignment

Why is `$model->insert($this->request->getJSON(true))` risky?

### Answer

The caller may submit fields the endpoint should not accept, such as an owner, role, or moderation flag. Select and validate allowed fields explicitly.

## Exercise 3: Missing delete target

What should the API return if the requested book does not exist?

### Answer

Usually `404 Not Found` with the API's stable JSON error shape.

## Coding challenge: Create a note endpoint

Accept JSON containing `title` and `body`, reject missing fields, insert only those values, and return the new ID.

### Solution

```php
$input = $this->request->getJSON(true) ?? [];
$title = trim((string) ($input['title'] ?? ''));
$body = trim((string) ($input['body'] ?? ''));

if ($title === '' || $body === '') {
    return $this->response->setStatusCode(422)->setJSON([
        'error' => ['code' => 'validation_failed', 'message' => 'Title and body are required.'],
    ]);
}

$id = $this->noteModel->insert(['title' => $title, 'body' => $body], true);
return $this->response->setStatusCode(201)->setJSON(['data' => ['id' => (int) $id]]);
```

In production, also authenticate the caller, set ownership on the server, validate length limits, and handle database errors safely.

## Key takeaways

- CRUD maps cleanly to HTTP methods and resource routes.
- Validate input and allowlist fields before writing.
- Bound reads, protect writes, and return intentional status codes.
