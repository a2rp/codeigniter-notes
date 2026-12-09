# Chapter 009 - Configure Application Settings and Environment Files

## Configuration controls how an app runs

Configuration contains settings that can change between a developer's computer, a test environment, and a live server. Examples include the base URL, database connection, logging threshold, and environment mode. Keeping these values configurable avoids editing application logic every time the app moves to another environment.

CodeIgniter stores configuration classes under `app/Config/`. The `env` file provides example environment variables. For local work, copy it to `.env` and change only the values needed by your local application.

## Set the application environment

In `.env`, set the environment for local development:

```ini
CI_ENVIRONMENT = development
app.baseURL = 'http://localhost:8080/'
```

Use a URL that matches the local server address and port you actually run. A production deployment should use its own environment and real base URL. Do not leave debug-oriented development settings enabled in production.

## Configure a local database

A local database group can be configured with values like these:

```ini
database.default.hostname = localhost
database.default.database = ci_learning
database.default.username = ci_user
database.default.password = local_password
database.default.DBDriver = MySQLi
database.default.port = 3306
```

The database name, username, password, driver, and port must match the database installation on your computer. These are example values, not universal credentials. Create a database user with only the access needed for the practice database.

Keep `.env` private. Check `.gitignore` and `git status` before committing. The public repository should contain a safe template or instructions, not your actual local password.

## Configuration classes and environment values

CodeIgniter configuration classes provide application defaults. Environment values can override a default without changing the class. This is useful when the same code runs locally and on a server with different database credentials.

For example, `app/Config/Database.php` defines database configuration. The environment values above can set the connection values for the local machine. If a setting seems ignored, check the spelling, whether the line is commented out, whether `.env` is in the project root, and which environment the app is using.

## Avoid committing secrets

Never place a real password in:

- A controller or model committed to Git.
- A browser-side JavaScript file.
- A public directory.
- A sample `.env` file intended for sharing.

When a secret is accidentally committed, deleting it in a later commit is not enough to make it private again. Replace the exposed credential and follow the hosting provider's process for rotating it.

## Exercise 1: Pick the environment

You are running the app on your own computer and want detailed local error information. Which environment name is appropriate for this local setup?

### Answer

Use `development` for the local environment. Production should use `production` and should not expose detailed errors to visitors.

## Exercise 2: Find a configuration problem

The app keeps using a sample database name even though you added a local database name to a file called `env.local`. Name two things to check.

### Answer

1. Confirm the file is named `.env` and is in the project root, as expected by the application setup.
2. Confirm that the setting is uncommented and spelled correctly, and that the application is loading the expected environment configuration.

## Exercise 3: Decide what is safe to commit

Can a file containing a real database password be committed because the repository is only used by a small team?

### Answer

No. Keep secrets out of source control even for a small team. Use private configuration and grant access only to the people and systems that need it.

## Coding challenge: Make a safe environment template

Write a shareable template that documents a base URL and database settings without including real credentials.

### Solution

```ini
CI_ENVIRONMENT = development
app.baseURL = 'http://localhost:8080/'

database.default.hostname = localhost
database.default.database = replace_with_local_database
database.default.username = replace_with_local_username
database.default.password = replace_with_local_password
database.default.DBDriver = MySQLi
database.default.port = 3306
```

This template shows the expected keys while making it clear that each developer must supply local values. Before sharing it, review it to make sure no actual password or private host name has slipped in.

## Key takeaways

- Configuration separates environment-specific values from application logic.
- Use `.env` for local values and protect it from source control.
- Keep development error settings separate from production settings.
- Rotate any credential that has been exposed.
