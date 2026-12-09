# Chapter 061 - Understand Worker Mode and Long-Running Requests

## Traditional requests versus persistent workers

In a traditional request model, a PHP process handles a request and request state is cleaned up afterward. Some server setups keep an application process alive to handle multiple requests. This can improve performance, but state that was safe to keep temporarily can leak into a later request if it is not reset.

Be careful with static variables, global containers, cached identity, open transactions, and mutable singleton services. Never assume a new request automatically means a fresh process.

## Make request work bounded

Keep web requests short. Long report generation, video processing, or large imports should usually be queued for a worker. Add timeouts, bounded retries, and a way to report job status. A request timeout does not always cancel work already running on a remote service.

Reusable service example:

```php
public function handle(Request $request)
{
    $this->currentUser->clear();
    $this->requestCache->clear();

    try {
        return $this->router->dispatch($request);
    } finally {
        $this->database->closeActiveTransactions();
        $this->currentUser->clear();
        $this->requestCache->clear();
    }
}
```

This is a conceptual lifecycle; use the runtime/framework's own worker lifecycle hooks rather than replacing its request handling. Test the actual process model used in production.

## Exercise 1: State leakage

A singleton stores the current user's ID and is not reset after a request. What could happen?

### Answer

A later request may reuse the previous identity, potentially exposing or modifying the wrong user's data.

## Exercise 2: Long email send

Should a user-facing request synchronously send thousands of emails before returning?

### Answer

No. Queue bounded work and process it asynchronously with retry and monitoring controls.

## Exercise 3: Worker assumptions

Why test under the same persistent-worker model used in deployment?

### Answer

State cleanup, timeouts, concurrency, and memory behavior can differ from one-request-per-process development setups.

## Coding challenge: Make an import asynchronous

Design a safe flow for importing a large CSV without keeping a browser request open.

### Solution

```text
1. Validate the upload and store it in private, non-executable storage.
2. Create an import job record owned by the authenticated user.
3. Enqueue the job ID; return 202 Accepted with the job ID.
4. A worker processes bounded batches and records progress.
5. Retry transient failures safely; make each batch idempotent.
6. Let the owner check status through an authorized endpoint.
```

## Key takeaways

- Persistent workers require deliberate request-state cleanup.
- Move long work to bounded background jobs.
- Test timeouts, retries, and state isolation in the production process model.
