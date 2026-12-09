# Chapter 066 - Write Unit Tests for Application Logic

## Test one focused behavior

A unit test checks a small piece of application logic in isolation. It usually avoids the database, network, and real file system. A useful test has a clear arrange, act, and assert structure.

Suppose a service calculates a discounted price:

```php
class DiscountCalculator
{
    public function apply(float $price, float $rate): float
    {
        if ($price < 0 || $rate < 0 || $rate > 1) {
            throw new InvalidArgumentException('Invalid price or rate.');
        }

        return round($price * (1 - $rate), 2);
    }
}
```

An illustrative PHPUnit test:

```php
public function testAppliesTenPercentDiscount(): void
{
    $calculator = new DiscountCalculator();

    $result = $calculator->apply(100.00, 0.10);

    $this->assertSame(90.0, $result);
}
```

Use exact assertions for the behavior, and add tests for boundary and invalid inputs. Ensure the project test bootstrap autoloads the tested class.

## Test outcomes and exceptions

Test the behavior a caller can observe, not private implementation details. For invalid input, assert that the expected exception is raised. Avoid coupling a test to local variable names or internal statement order.

## Exercise 1: Choose an assertion

The result should be exactly the string `Welcome, Mira!`. Which assertion is clearer: `assertTrue($result)` or `assertSame('Welcome, Mira!', $result)`?

### Answer

`assertSame()` states the exact expected value and type, so it is clearer.

## Exercise 2: Boundary case

What additional case should a discount calculator test for rate 0?

### Answer

The returned price should remain unchanged, for example 25.50 remains 25.50.

## Exercise 3: Private method

Should a test use reflection to call every private helper directly?

### Answer

Usually no. Test public behavior. If a helper contains substantial independent logic, extract it into a focused class with a public contract.

## Coding challenge: Test invalid discount rate

Write a test that verifies a rate above 1 throws `InvalidArgumentException`.

### Solution

```php
public function testRejectsRateAboveOne(): void
{
    $calculator = new DiscountCalculator();

    $this->expectException(InvalidArgumentException::class);
    $calculator->apply(100.00, 1.2);
}
```

## Key takeaways

- Keep unit tests focused and independent from external systems.
- Cover normal cases, boundaries, and invalid input.
- Assert the public behavior that matters to callers.
