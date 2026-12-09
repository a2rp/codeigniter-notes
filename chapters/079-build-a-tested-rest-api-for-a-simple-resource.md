# Chapter 079 - Build a Tested REST API for a Simple Resource

## Project goal

Build a JSON API for a `tasks` resource. Each task has an ID, title, description, completion flag, and owner ID. A signed-in user may read and change only their own tasks. Keep response shapes consistent and test the HTTP contract.

## Route and controller plan

```text
GET    /api/tasks       list caller's tasks
POST   /api/tasks       create a task
GET    /api/tasks/{id}  read caller's task
PATCH  /api/tasks/{id}  update allowed fields
DELETE /api/tasks/{id}  delete caller's task
```

Register routes with appropriate authentication filters. In every query, scope the task to the verified caller. Never accept owner ID from JSON. Validate title length and the boolean completion value before writing.

Example create logic:

```php
$input = $this->request->getJSON(true) ?? [];
$title = trim((string) ($input['title'] ?? ''));

if ($title === '' || mb_strlen($title) > 120) {
    return $this->response->setStatusCode(422)->setJSON([
        'error' => ['code' => 'validation_failed', 'message' => 'Title must be 1 to 120 characters.'],
    ]);
}

$id = $this->taskModel->insert([
    'title' => $title,
    'owner_id' => $identity->id,
    'is_complete' => false,
], true);

return $this->response->setStatusCode(201)->setJSON(['data' => ['id' => (int) $id, 'title' => $title]]);
```

Use framework validation rules in the full implementation. A missing or foreign task should not disclose private record data.

## Test plan

- List returns only the caller's records.
- Create accepts valid JSON and rejects invalid title.
- Missing authentication returns 401.
- Reading or changing another user's task is denied or safely reported as not found.
- Delete returns the documented no-content response.

Use isolated test data and fake identity setup; do not reuse production records.

## Exercises with answers

### Exercise 1: Owner field

Why does the server set `owner_id` from `$identity`?

**Answer:** Request data is controlled by the caller. The verified identity is the trusted source for ownership.

### Exercise 2: Other user's task

Should `GET /api/tasks/123` reveal the title if task 123 belongs to another user?

**Answer:** No. Scope the query to the current owner and return a safe denial/not-found result.

### Exercise 3: Test isolation

Why create a second user and task in the authorization test?

**Answer:** It proves that owner scoping works rather than only proving that a user can read their own record.

## Coding challenge: Owner-scoped lookup

Write a model query that finds task ID `$id` only if it belongs to `$ownerId`.

### Solution

```php
$task = $this->taskModel
    ->where('id', $id)
    ->where('owner_id', $ownerId)
    ->first();
```

If no row is returned, send the API's safe not-found response. Validate the identity before constructing this query and apply the same scope to update/delete operations.

## Acceptance checklist

- Routes use appropriate methods and authentication filters.
- All record operations enforce ownership server-side.
- Input is validated and fields are allowlisted.
- Status codes and JSON shapes are documented and tested.
