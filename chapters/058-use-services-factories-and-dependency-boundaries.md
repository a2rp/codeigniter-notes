# Chapter 058 - Use Services, Factories, and Dependency Boundaries

## What is a service?

A service groups a useful application responsibility behind a clear interface. Examples include sending notifications, calculating shipping, or generating a report. Controllers can coordinate services without containing every detail.

CodeIgniter has built-in services accessed through helpers such as `service('cache')`. Applications can also define their own services and factories. A custom service registration belongs in the project's `Config\Services` class and should follow the installed version's conventions.

Example service class:

```php
namespace App\Services;

class GreetingService
{
    public function forName(string $name): string
    {
        return 'Hello, ' . trim($name) . '!';
    }
}
```

Keep service classes focused and avoid making them enormous collections of unrelated methods.

## Dependency boundaries

Depending directly on a database connection or email provider everywhere makes changes and testing harder. A service can depend on a small interface, while a factory supplies the real implementation. Tests can supply a fake implementation.

Avoid hidden global state. Request-scoped data such as the current user should not accidentally persist in a shared singleton across long-running requests. Prefer explicit method parameters or properly scoped services.

## Exercise 1: Controller responsibility

Should a controller contain all of the invoice calculation rules, email construction, and persistence code?

### Answer

No. Let the controller coordinate the request and delegate focused business work to services and models.

## Exercise 2: Why use an interface?

How can an interface help replace a real email provider during a test?

### Answer

The service can depend on the interface, and the test can inject a fake implementation that records calls without sending real email.

## Exercise 3: Shared identity state

Why is storing a current user's ID in a global singleton risky in a worker process?

### Answer

The process may serve another request later. If state is not reset, the next request could inherit the previous user's identity.

## Coding challenge: Extract a price calculator

Create a service that applies a 10% discount to a non-negative price and returns the final amount rounded to two decimals.

### Solution

```php
namespace App\Services;

class PriceCalculator
{
    public function withTenPercentDiscount(float $price): float
    {
        if ($price < 0) {
            throw new \InvalidArgumentException('Price cannot be negative.');
        }

        return round($price * 0.90, 2);
    }
}
```

The controller can call this service after validating user input. Unit tests can check values such as 100.00 becoming 90.00 and negative input being rejected.

## Key takeaways

- Keep responsibilities focused and move reusable business rules out of controllers.
- Use factories/interfaces when they create a useful testing or replacement boundary.
- Be careful about shared state in long-running or concurrent processes.
