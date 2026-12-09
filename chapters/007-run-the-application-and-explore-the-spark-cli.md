# Chapter 007 - Run the Application and Explore the Spark CLI

## What Spark is

Spark is the command-line tool that comes with a CodeIgniter application. It can start a local development server, show available commands, run migrations, create code, and perform other project tasks. Run it from the project root, where the `spark` file is located.

## Start the local development server

In the terminal, move into the project folder and run:

```text
php spark serve
```

The command starts a local server and prints an address, commonly `http://localhost:8080`. Open the displayed address in a browser. Keep the terminal open while using the server; stop it with `Ctrl+C` when finished.

The local server is meant for development. Use the web server and document-root setup appropriate for a deployed application in production. The `public/` directory is intended to be the publicly served web root so that application source and configuration files are not directly exposed.

## Explore the command list

Ask Spark to show its available commands:

```text
php spark
```

To inspect command help, use the help option shown by the command output or run:

```text
php spark help serve
```

Command availability may depend on the framework version and installed packages. Use the help for the project you are working on rather than assuming that every application has identical commands.

## Common command examples

```text
php spark routes
php spark migrate
php spark test
```

These commands display the application's route table, apply configured database migrations, or run tests. A command that changes a database should be used only after confirming which database connection it will use. During practice, prefer a disposable local database.

## Troubleshoot a server that will not start

- **`Could not open input file: spark`:** the terminal is not in the project root, or the project is incomplete.
- **Port is already in use:** stop the other local server or choose another port using the option supported by your installed version.
- **PHP extension error:** enable the required extension for the same PHP CLI executable.
- **Browser cannot connect:** read the address printed by Spark and check that the server process is still running.
- **Wrong page appears:** inspect the route table and verify which route matches the requested path.

## Exercise 1: Where do you run Spark?

Should `php spark serve` be run from the project root or from the `app/Views` folder?

### Answer

Run it from the project root, where the `spark` file is located.

## Exercise 2: Is the development server for production?

Should you use `php spark serve` as the production web server for a public application?

### Answer

No. It is intended for local development. A production deployment should use a properly configured web server whose document root points to the application's `public/` directory.

## Exercise 3: A route is missing

The homepage loads, but `/courses` returns a not-found page. What command can help you inspect the registered routes?

### Answer

Run `php spark routes` from the project root, then check whether a route for the expected HTTP method and URI is present.

## Coding challenge: Create a first-run checklist

Write a terminal checklist that starts the app, checks its routes, and reminds you how to stop the local server.

### Solution

```text
1. Open a terminal in the project root.
2. Run: php spark routes
3. Run: php spark serve
4. Open the local address printed by Spark.
5. Keep the terminal open while testing.
6. Press Ctrl+C to stop the development server.
```

This checklist uses read-only route inspection before starting the server and does not run database-changing commands.

## Key takeaways

- Run Spark from the project root.
- `php spark serve` starts a local development server.
- Spark commands can inspect routes, run tests, and manage migrations.
- The public web root should be the `public/` directory in a deployment.
