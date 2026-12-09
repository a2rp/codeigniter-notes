# Chapter 057 - Build a Custom Command-Line Task

## When to make a command

A custom CLI command is useful for repeatable maintenance work: importing a trusted data file, rebuilding a search index, or reporting stale records. It should be safe to run intentionally and should not assume a browser request exists.

Create a command class under the project's command namespace and provide a group, name, and description. Example outline:

```php
namespace App\Commands;

use CodeIgniter\CLI\BaseCommand;
use CodeIgniter\CLI\CLI;

class ReportStaleCourses extends BaseCommand
{
    protected $group = 'Maintenance';
    protected $name = 'courses:stale';
    protected $description = 'Report courses not updated recently.';

    public function run(array $params)
    {
        $count = service('courseReport')->countStale();
        CLI::write('Stale courses: ' . $count);
    }
}
```

The service shown is application-specific. Use dependency boundaries to keep business logic testable; the command should parse options, call the service, and display a result.

## Parse arguments and be safe

Use documented options for filters and dry-run behavior. Validate every argument. For commands that modify records, show a summary and require a deliberate option or confirmation when the impact is broad. Log the run and return a meaningful exit status so automation can detect failures.

```text
php spark courses:stale
```

Protect commands that expose sensitive information. A CLI is not automatically safe just because it runs outside a browser; server users and CI jobs still need appropriate permissions.

## Exercise 1: Command responsibility

Should all database business rules be implemented directly inside the command class?

### Answer

No. Put reusable business logic in a service and let the command handle CLI input/output.

## Exercise 2: Dry run

What does a dry-run option help with before bulk updates?

### Answer

It lets an operator preview the affected records or planned changes without applying them.

## Exercise 3: Exit status

Why should a command return a non-success exit status when its task fails?

### Answer

Schedulers and deployment pipelines can detect the failure and avoid reporting a false success.

## Coding challenge: Count pending messages

Design a `messages:pending` command that prints the number of pending messages using a service.

### Solution

```php
class CountPendingMessages extends BaseCommand
{
    protected $group = 'Reports';
    protected $name = 'messages:pending';
    protected $description = 'Print the number of pending messages.';

    public function run(array $params)
    {
        $count = service('messageQueueReport')->pendingCount();
        CLI::write('Pending messages: ' . (int) $count);
    }
}
```

Register/discover it according to the project's CodeIgniter setup, then run `php spark messages:pending` and test the report service separately.

## Key takeaways

- Commands make repeatable operational work explicit.
- Keep logic in services and validate CLI options.
- Add previews, permissions, and meaningful failure statuses for risky tasks.
