# Chapter 065 - Set Up the Test Environment and Test Commands

## Why a separate test environment matters

Tests should be repeatable and should not use production services or valuable production data. Configure a test environment with its own database, fake or sandbox mail, temporary file storage, and predictable application settings.

CodeIgniter projects commonly use PHPUnit and provide a `spark test` command when the testing dependencies are installed. Check the project configuration and installed versions before selecting a command.

```text
php spark test
```

You can also run the project's test runner directly if configured. Run tests from the repository root so bootstrap and configuration are found.

## Keep tests deterministic

Tests should arrange data, perform an action, and assert the outcome. Reset or isolate database state between tests. Avoid relying on a real network, current time, random ordering, or external account unless the test is explicitly an integration test.

Use environment variables and test configuration for secrets; prefer fake services for unit tests. Never point tests at a production database.

## Organize test suites

Use unit tests for isolated logic, feature tests for HTTP behavior, and integration tests when several real components must work together. Name tests after the behavior they prove. A failing test should help locate the broken expectation.

## Exercise 1: Production database

Is it acceptable to run cleanup tests against production because the table has test rows?

### Answer

No. Tests may delete or alter more than expected. Use an isolated, disposable test database.

## Exercise 2: External email

Why use a fake mail service for a test that verifies a welcome message is requested?

### Answer

It keeps the test deterministic and avoids sending real email or relying on network/provider availability.

## Exercise 3: Flaky current date

How can a test that depends on “today” fail on another day?

### Answer

The result changes as time passes. Inject a clock or freeze time in the test so the expected date is controlled.

## Coding challenge: Test setup checklist

Create a safe setup checklist for a CI test job.

### Solution

```text
1. Install locked development dependencies.
2. Load test-only environment settings.
3. Start an isolated temporary database and apply migrations.
4. Use fake email, storage, and external APIs where possible.
5. Run: php spark test
6. Save test output and clean up temporary resources.
```

## Key takeaways

- Keep tests isolated from production systems and data.
- Control time, randomness, and external dependencies.
- Run tests using the same documented command developers and CI use.
