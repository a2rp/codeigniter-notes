# Chapter 054 - Log Events and Handle Application Errors

## Logs help explain what happened

Logs record useful events for troubleshooting and operations. CodeIgniter provides `log_message()` for application messages:

```php
log_message('info', 'Order {orderId} was accepted.', ['orderId' => $orderId]);
log_message('error', 'Payment provider request failed for order {orderId}.', ['orderId' => $orderId]);
```

Use levels consistently: debug for development detail, info for normal important events, warning for unusual recoverable situations, and error for failures needing attention. Keep tokens, passwords, full payment data, and unnecessary personal data out of logs.

## Handle errors safely

During local development, detailed error pages can help locate a bug. In production, show a generic failure page or JSON error and keep stack traces in protected logs. Ensure the production environment is configured correctly and debug output is disabled.

An API can return a stable error while logging internal context:

```php
try {
    $result = $this->paymentService->charge($order);
} catch (PaymentUnavailable $exception) {
    log_message('error', 'Payment service unavailable for order {id}.', ['id' => $order->id]);

    return $this->response->setStatusCode(503)->setJSON([
        'error' => ['code' => 'service_unavailable', 'message' => 'Try again later.'],
    ]);
}
```

Catch specific exceptions you can handle; do not swallow every error and pretend the operation succeeded. Avoid logging exception messages if they may contain sensitive provider data.

## Correlate requests

A request ID helps connect a user-visible failure to its protected server log entry. Generate it on the server or validate a trusted upstream ID, then return it to the caller and include it in logs. Do not use it as an authentication secret.

## Exercise 1: Log a password?

Should a failed sign-in log include the submitted password to reproduce the problem?

### Answer

Never. Record a safe event and perhaps a non-sensitive account reference or request ID, but never log the password.

## Exercise 2: Production stack trace

Should an API return a raw stack trace when a database call fails?

### Answer

No. Return a safe error and keep diagnostics in access-controlled logs.

## Exercise 3: Catch all exceptions

Why can an empty `catch (Throwable $e) {}` block be harmful?

### Answer

It hides failures and may let the application continue in an invalid state. Handle known cases and let unexpected failures reach the framework's error handling.

## Coding challenge: Handle a missing report

Log a request ID for an unexpected report generation failure and return a safe 500 JSON response.

### Solution

```php
$requestId = bin2hex(random_bytes(8));

try {
    $report = $this->reportService->build($filters);
} catch (\RuntimeException $exception) {
    log_message('error', 'Report build failed. Request ID: {requestId}', ['requestId' => $requestId]);

    return $this->response
        ->setStatusCode(500)
        ->setHeader('X-Request-Id', $requestId)
        ->setJSON(['error' => ['code' => 'internal_error', 'message' => 'The report could not be created.']]);
}

return $this->response->setJSON(['data' => $report]);
```

Adapt exception types and reporting to the service. Do not include private filter values in the log unless necessary and approved.

## Key takeaways

- Log meaningful events with consistent levels and enough context to investigate.
- Protect logs and redact secrets and sensitive personal data.
- Show safe errors to users and detailed diagnostics only to authorized operators.
