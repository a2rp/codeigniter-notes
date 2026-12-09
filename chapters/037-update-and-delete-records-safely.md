# Chapter 037 - Update and Delete Records Safely

## Updating a record

An update request should identify the target record, validate the new values, verify the user's permission, and change only the intended fields. Use the model rather than building SQL by concatenating request values.

```php
$course = $courseModel->find($id);

if ($course === null) {
    throw \CodeIgniter\Exceptions\PageNotFoundException::forPageNotFound();
}

if (! $this->validate(['title' => 'required|min_length[3]|max_length[120]'])) {
    return view('courses/edit', [
        'course' => $course,
        'validation' => $this->validator,
    ]);
}

$courseModel->update($id, [
    'title' => trim((string) $this->request->getPost('title')),
]);
```

This outline updates one allowed field. The model's `$allowedFields` should exclude fields that the form must never change, such as `owner_id`, timestamps, or an administrative flag.

## Verify ownership before changing data

A valid ID is not permission. Load the record and compare its owner with the authenticated user or call a dedicated authorization policy. Perform the check on the server for every update and delete endpoint. Hiding an edit button in HTML does not protect a route from a direct request.

## Delete deliberately

```php
$course = $courseModel->find($id);

if ($course === null) {
    throw \CodeIgniter\Exceptions\PageNotFoundException::forPageNotFound();
}

// Check that the current user may delete this record first.
$courseModel->delete($id);
```

Deletion should normally happen through a state-changing method such as POST or DELETE, not a GET link. For important data, consider soft deletes, confirmation, audit history, or a reversible archive operation.

## Handle conflicts and failures

An update may fail because the row was changed by another user, a constraint was violated, or the database is unavailable. Show a safe message and log details privately. If simultaneous edits matter, use a version field or timestamp to detect stale updates rather than silently overwriting another person's work.

## Exercise 1: Identify the authorization rule

The request contains a valid course ID. Is that enough to allow a learner to update it?

### Answer

No. The server must confirm the user is permitted to update that course, for example by checking ownership or a role-based policy.

## Exercise 2: Choose a method for deletion

Should clicking a normal GET link immediately delete a course?

### Answer

No. Deletion changes state and should use an appropriate state-changing request with authorization and CSRF protection for browser forms.

## Exercise 3: Protect owner ID

Should a course edit form submit `owner_id` and let the model update it from the request?

### Answer

Usually no. The owner field should be controlled by trusted server logic and excluded from the form's allowed update fields.

## Coding challenge: Update only a title you own

Write a controller outline that loads a course, verifies that its owner ID matches the signed-in user ID, validates a title, and updates only the title.

### Solution

```php
$course = $courseModel->find($id);

if ($course === null) {
    throw \CodeIgniter\Exceptions\PageNotFoundException::forPageNotFound();
}

$currentUserId = (int) user_id(); // Replace with the application's verified identity API.

if ((int) $course['owner_id'] !== $currentUserId) {
    return $this->response->setStatusCode(403);
}

if (! $this->validate(['title' => 'required|min_length[3]|max_length[120]'])) {
    return view('courses/edit', [
        'course' => $course,
        'validation' => $this->validator,
    ]);
}

$courseModel->update($id, [
    'title' => trim((string) $this->request->getPost('title')),
]);

return redirect()->to('/courses/' . $id);
```

`user_id()` is a placeholder for the identity method provided by the authentication setup used in the application; do not assume it exists in a plain starter. The check must use an identity already verified by the server.

## Key takeaways

- Load and verify a record before changing it.
- Validate input and authorize the current user for each operation.
- Update only intended fields and keep owner or admin fields server-controlled.
- Treat deletion as a deliberate state-changing action with safe recovery where needed.
