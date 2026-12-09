# Chapter 056 - Create Spark Commands for Everyday Development

## What is Spark?

Spark is CodeIgniter's command-line tool. From the project root, `php spark` lists available commands. Commands help with migrations, cache management, generators, serving a local app, and project-specific maintenance.

Useful examples:

```text
php spark
php spark routes
php spark migrate
php spark serve
```

The available commands depend on the project and installed framework version. Review a command's help before running it, especially when it changes data or configuration.

## Run commands from the project root

The current directory matters because Spark loads the project bootstrap and configuration. A database migration command may change a database, so point your environment at the intended local or test database and back up important data first.

```text
php spark migrate --help
php spark migrate
```

Never assume that a command run locally is harmless if environment variables point to a production database. Verify configuration before destructive operations.

## Use commands in a workflow

An everyday loop may be:

1. Inspect registered routes with `php spark routes`.
2. Run tests using the configured test command.
3. Apply local migrations after reviewing them.
4. Start a local development server with `php spark serve`.

Do not expose the development server publicly as a production server.

## Exercise 1: List routes

Which command helps inspect registered routes?

### Answer

Run `php spark routes` from the project root.

## Exercise 2: Wrong database risk

Why check environment configuration before `php spark migrate`?

### Answer

The command may modify whichever database the environment selects. A mistaken production connection could alter live schema or data.

## Exercise 3: Development server

Is `php spark serve` a replacement for a production web server setup?

### Answer

No. It is intended for local development and testing.

## Coding challenge: Verify before migration

Write a safe mini-procedure for applying a new migration locally.

### Solution

```text
1. Open the project root and verify the active environment.
2. Confirm database credentials point to the local development database.
3. Review the migration file and back up any valuable local data.
4. Run: php spark migrate --help
5. Run: php spark migrate
6. Inspect the database and run the relevant tests.
```

## Key takeaways

- Spark provides framework and application commands.
- Run it from the project root and inspect help when uncertain.
- Verify the selected environment before commands that change data.
