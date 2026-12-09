# Chapter 059 - Respond to Application Events and Lifecycle Hooks

## Events connect related actions

An event announces that something happened, such as an order being placed. A listener can react by sending a notification, updating a search index, or recording an audit event. This reduces direct coupling between the code that performs the action and optional follow-up work.

CodeIgniter provides an Events feature for registering and triggering callbacks. A conceptual example:

```php
// After the order is committed successfully:
Events::trigger('order.created', $orderId);

// Registered listener:
Events::on('order.created', static function (int $orderId): void {
    service('orderNotifier')->sendReceipt($orderId);
});
```

Check the framework version's event registration conventions and where listeners are initialized. The event should fire after the business operation succeeds; avoid announcing an order that later rolls back.

## Keep event handlers predictable

Use clear event names and small payloads, often identifiers rather than full sensitive models. Make handlers idempotent when retries are possible. A listener failure should not silently corrupt the main operation. For critical side effects, use a durable queue or an outbox pattern rather than relying on an in-process callback.

Lifecycle hooks are callbacks around framework or model operations. They can be convenient for small cross-cutting behavior, but avoid hiding major business rules inside hooks because execution order can be hard to see.

## Exercise 1: Event payload

Should an event include a user's password so a listener can use it?

### Answer

No. Never include credentials. Pass only the minimum information required, such as an entity ID.

## Exercise 2: Failed transaction

When should `order.created` be triggered if the order is saved inside a transaction?

### Answer

After the transaction commits successfully. Otherwise a listener might send a receipt for an order that does not exist.

## Exercise 3: Critical side effect

Why might a payment confirmation need a durable queue/outbox instead of only an in-process event?

### Answer

The process can terminate after committing data but before the listener runs. Durable work can be retried and reconciled.

## Coding challenge: Notify after enrollment

Design the event flow for a successful enrollment and a listener that sends a confirmation.

### Solution

```php
$enrollmentId = $this->enrollmentService->create($learnerId, $courseId);
// The service commits the enrollment before dispatching the event.
Events::trigger('enrollment.created', $enrollmentId);
```

```php
Events::on('enrollment.created', static function (int $id): void {
    service('enrollmentNotifier')->sendConfirmation($id);
});
```

For critical delivery, enqueue the event in a durable system after commit and make the confirmation operation safe to retry.

## Key takeaways

- Events communicate that a completed action occurred.
- Keep payloads minimal and handlers focused.
- Use durable mechanisms for critical work that must survive process failure.
