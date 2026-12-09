# Chapter 032 - Connect CodeIgniter to a Local Practice Database

## Create a practice database

A database is where an application can persist structured records between requests. Use a local database for learning, and keep it separate from any production data.

For a MySQL-compatible server, an administrator can create a database and a limited local user with commands like these:

```sql
CREATE DATABASE ci_practice
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_general_ci;

CREATE USER 'ci_practice_user'@'localhost'
    IDENTIFIED BY 'replace_with_a_local_password';

GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, ALTER, INDEX, DROP
    ON ci_practice.*
    TO 'ci_practice_user'@'localhost';
```

These commands are for a local practice environment. Follow the database server's permission rules and use a strong local password. A production application should use a separate account with only the permissions it needs, and secrets should be managed privately.

## Configure the application

Set the local connection values in `.env`:

```ini
database.default.hostname = localhost
database.default.database = ci_practice
database.default.username = ci_practice_user
database.default.password = replace_with_a_local_password
database.default.DBDriver = MySQLi
database.default.port = 3306
```

The user, database, host, and password must match the database setup. The PHP runtime also needs the driver extension enabled.

## Test the connection with application code

Once configuration is correct, a small temporary controller action can request the configured connection and run a simple query:

```php
$db = db_connect();
$row = $db->query('SELECT 1 AS connected')->getRowArray();

return $this->response->setJSON($row);
```

Remove temporary diagnostic actions after confirming the setup. Do not expose database diagnostics publicly in a production application.

If the connection fails, check the database server is running, the selected database exists, the credentials are correct, the PHP driver is enabled, and the `.env` file is loaded. Do not solve a local permission problem by granting every database user full administrative access.

## Exercise 1: Why use a practice database?

Why should a beginner avoid experimenting on a production database?

### Answer

Experiments can alter or delete real records. A separate practice database allows safe learning and cleanup.

## Exercise 2: Select the host

The database server runs on the same computer as the app. What is a common local hostname?

### Answer

`localhost` is a common local hostname, though the actual host may differ if the database runs in a container or another machine.

## Exercise 3: Pick minimum permissions

Should a normal application database user receive server-wide administrator privileges to insert course records?

### Answer

No. Grant only the needed permissions on the application's database. Keep administrative privileges for controlled setup tasks.

## Coding challenge: Build a local connection checklist

Write a checklist for diagnosing a failed database connection without exposing secrets.

### Solution

```text
1. Confirm the local database server is running.
2. Confirm the practice database exists.
3. Check the host, port, username, and password in private .env settings.
4. Confirm the configured PHP database extension is enabled.
5. Confirm the app is loading the expected environment.
6. Test with a harmless read-only query such as SELECT 1.
7. Keep the diagnostic result private and remove temporary public test routes.
```

Do not paste passwords into shared logs or issue trackers. If a secret was exposed, replace it.

## Key takeaways

- Use a local practice database and a limited database user.
- Match `.env` settings to the actual database installation.
- Use harmless checks such as `SELECT 1` when testing connectivity.
- Never publish credentials or leave diagnostic routes exposed.
