# Chapter 041 - Protect Multi-Step Changes with Transactions

## What a transaction does

A database transaction groups related operations so they can succeed or fail together. If a course must be created along with its first lesson, saving only one of them can leave inconsistent data. A transaction lets the application commit the full group or roll it back when a step fails.

The common idea is:

```text
begin transaction
  save course
  save first lesson
if every step succeeds: commit
otherwise: roll back
```

## Use CodeIgniter transaction helpers

```php
$db = db_connect();

$db->transStart();

$db->table('courses')->insert([
    'title' => 'PHP Basics',
    'slug' => 'php-basics',
    'status' => 'draft',
]);
$courseId = $db->insertID();

$db->table('lessons')->insert([
    'course_id' => $courseId,
    'title' => 'Welcome',
    'position' => 1,
]);

$db->transComplete();

if ($db->transStatus() === false) {
    return $this->response->setStatusCode(500)
        ->setJSON(['message' => 'The course could not be created.']);
}
```

The exact behavior depends on the database driver and transaction configuration. Check the result and log diagnostic details privately. The client should receive a safe message rather than raw SQL errors.

## Keep the transaction short

Do not keep a transaction open while waiting for a user, sending a slow email, or calling an external API. Long transactions can lock records and reduce performance. Save the related database changes together, commit, and then perform work that can safely happen afterward.

If an operation needs a database change and an external side effect, such as sending an email, plan how to handle partial failure. A queue or outbox pattern can help in larger systems. Do not assume that a database rollback can undo an email already sent.

## Know which operations belong together

Use a transaction when multiple database changes must maintain one invariant. Examples include transferring a balance between accounts or creating an order and its line items. A single independent read usually does not need a transaction block.

## Exercise 1: Choose a transaction

An order and its line items must be stored together. Why use a transaction?

### Answer

If one insert fails, the transaction can roll back the other changes so the database does not keep an incomplete order.

## Exercise 2: Email inside a transaction

Should the application hold a database transaction open while waiting for a remote email provider?

### Answer

Usually no. Keep transactions short. Commit the database work first and handle email through a reliable post-commit process or queue.

## Exercise 3: What can rollback undo?

Can a database rollback unsend an email that was already delivered?

### Answer

No. A database transaction can undo database work, not an external side effect that already happened.

## Coding challenge: Save a course and lesson atomically

Write a transaction outline that inserts a course, uses its new ID to insert an introductory lesson, and checks whether the transaction succeeded.

### Solution

```php
$db = db_connect();
$db->transStart();

$db->table('courses')->insert([
    'title' => 'HTTP Basics',
    'slug' => 'http-basics',
    'status' => 'draft',
]);
$courseId = $db->insertID();

$db->table('lessons')->insert([
    'course_id' => $courseId,
    'title' => 'What is a request?',
    'position' => 1,
]);

$db->transComplete();

if ($db->transStatus() === false) {
    // Log diagnostic details privately and return a safe failure response.
} else {
    // Continue with the success response after the database work commits.
}
```

Validate inputs and check authorization before starting. Ensure both tables use a storage engine that supports transactions, and test the failure path with a disposable database.

## Key takeaways

- Transactions group related database changes.
- Commit the complete operation or roll it back when a step fails.
- Keep transactions short and check their status.
- External side effects need a separate reliability plan.
