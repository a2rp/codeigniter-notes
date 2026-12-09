# Chapter 069 - Use Mocks, Stubs, and Test Data Factories

## Replace external dependencies in focused tests

A stub returns prepared values. A mock also verifies that an interaction happened, such as a notification service being called once. Use fakes for lightweight working substitutes, such as an in-memory message collector.

These tools help test a service without sending email, contacting an external API, or relying on the current clock. Do not mock every object; excessive mocks can make tests mirror implementation instead of behavior.

Conceptual example:

```php
$mailer = new FakeMailer();
$service = new EnrollmentService($mailer);

$service->enroll($learnerId, $courseId);

$this->assertCount(1, $mailer->messages);
```

The fake should implement the same interface as the real mailer so the service uses either implementation consistently.

## Create reliable test data

A factory builds records with sensible defaults and lets a test override only what matters:

```php
$course = CourseFactory::new()->withTitle('Intro to PHP')->create();
$draft = CourseFactory::new()->withStatus('draft')->create();
```

Factories can reduce repeated setup, but keep them easy to inspect and deterministic. Do not create hidden related records that a test does not need.

## Exercise 1: Stub or real API?

Should a unit test call a paid external shipping API to check a price calculation?

### Answer

No. Stub the API result for the unit test. Keep a separate integration test for the real boundary if needed, using a sandbox and controlled credentials.

## Exercise 2: Factory default

Why should a test override the factory's default status when testing draft-specific behavior?

### Answer

The test should make its important assumption visible instead of silently depending on a hidden default that may change.

## Exercise 3: Mock every method

Why can a test that asserts a long sequence of internal method calls be brittle?

### Answer

It breaks when implementation changes even if user-visible behavior remains correct. Assert outcomes and only important boundaries.

## Coding challenge: Fake a notification sender

Create a small fake that records recipient and message pairs for an enrollment test.

### Solution

```php
class FakeNotifier implements NotifierInterface
{
    public array $sent = [];

    public function send(string $recipient, string $message): void
    {
        $this->sent[] = ['recipient' => $recipient, 'message' => $message];
    }
}
```

Inject it into the enrollment service, perform the enrollment, then assert the recorded recipient and expected message. The fake must never contact the real provider.

## Key takeaways

- Use stubs, fakes, and mocks to isolate meaningful external boundaries.
- Factories reduce repetitive setup while making assumptions visible.
- Assert important behavior, not every private call sequence.
