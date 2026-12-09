# Chapter 049 - Add Authorization Checks for Roles and Ownership

## Authorization answers “may this caller do it?”

After authentication, the application knows who is making a request. Authorization checks whether that identity may perform the requested action on the requested resource. Knowing that a user is signed in does not make every record theirs.

Two common checks are:

- **Role or capability:** can the caller manage courses?
- **Ownership or relationship:** does the requested record belong to the caller or a group they can access?

## Enforce access on the server

Never rely on a hidden button or a client-supplied `owner_id`. A user can edit browser requests. Derive identity from the verified authentication context, then check permissions before reading or changing protected data.

```php
$identity = $this->currentIdentity->get(); // populated only after authentication
$course = $this->courseModel->find($id);

if ($course === null) {
    return $this->notFoundResponse();
}

if ((int) $course['owner_id'] !== $identity->id && ! $identity->can('courses.manage')) {
    return $this->response->setStatusCode(403)->setJSON([
        'error' => ['code' => 'forbidden', 'message' => 'You cannot change this course.'],
    ]);
}
```

The identity service shown is application-specific; use the project's verified auth mechanism. For sensitive data, consider whether a 404 response is preferable to avoid revealing that a record exists.

## Apply checks to every operation

Check access when listing, viewing, updating, downloading, and deleting resources. A secure edit page does not protect an API route that updates the same record. Put reusable policy logic in a service or policy class, and test both allowed and denied cases.

For collection queries, scope the query itself when appropriate:

```php
$rows = $this->documentModel
    ->where('owner_id', $identity->id)
    ->findAll();
```

Do not load every user's data and filter it only in the view.

## Exercise 1: Hidden button

The UI hides the Delete button for non-admins. Is that enough?

### Answer

No. The server must check the permission on every delete request. Clients can call endpoints directly.

## Exercise 2: Trusting owner ID

The submitted JSON contains `owner_id: 8`. Should the controller use that value to decide ownership?

### Answer

No. Use the authenticated identity created by server-side verification. A client can change submitted JSON.

## Exercise 3: Two dimensions

A user has the `editor` role but does not own a private draft. What must the app still check?

### Answer

It must check whether that role grants access to this specific draft or whether a separate ownership/group policy is required. A broad role should not silently override resource-level rules.

## Coding challenge: Restrict note editing

Allow a note's owner or a user with `notes.manage` capability to update it. Reject everyone else.

### Solution

```php
$identity = $this->currentIdentity->get();
$note = $this->noteModel->find($id);

if ($note === null) {
    return $this->notFoundResponse();
}

$isOwner = (int) $note['owner_id'] === $identity->id;
$canManage = $identity->can('notes.manage');

if (! $isOwner && ! $canManage) {
    return $this->response->setStatusCode(403)->setJSON([
        'error' => ['code' => 'forbidden', 'message' => 'You cannot edit this note.'],
    ]);
}

// Validate allowed fields, then perform the update.
```

## Key takeaways

- Authentication identifies; authorization permits or denies.
- Check both broad capabilities and resource relationships as needed.
- Enforce access in server code for every protected route.
