# Chapter 005 - Prepare PHP, Composer, and a Local Development Environment

## The tools you need

Before creating an application, make sure the computer has the basic tools used to run and install it:

- **PHP CLI:** runs PHP from a terminal and reports the PHP version.
- **Composer:** installs PHP packages and maintains the project dependency files.
- **A terminal:** runs PHP, Composer, and the application command-line tools.
- **A code editor:** edits PHP, configuration, and view files.
- **A database:** needed when you reach the database chapters; it can be installed later.

The required PHP version and enabled extensions depend on the CodeIgniter release and packages in your project. Check the project requirements before choosing a PHP installation. Do not assume that a PHP version on one computer is automatically supported everywhere.

## Check the command-line tools

Open a terminal and run:

```text
php --version
composer --version
```

The first command should print a PHP version. The second should print a Composer version. If the terminal reports that a command is not recognized, the executable may not be installed or its folder may not be in the system `PATH`.

Check which PHP executable the terminal finds:

```text
where php
```

On macOS or Linux, the similar command is:

```text
which php
```

If several PHP installations are listed, note which one runs when you type `php`. A web server and terminal can sometimes use different PHP installations, which causes confusing differences.

## Check enabled extensions

PHP extensions add features such as database drivers and image processing. List enabled extensions with:

```text
php -m
```

Compare the output with the requirements for the CodeIgniter version and packages you plan to use. If a needed extension is missing, enable or install it for the same PHP installation used by the terminal.

## Keep projects in a clear folder

Create a practice folder with a simple path, for example:

```text
projects/
  ci-learning/
```

Avoid putting a project in a system folder that requires administrator privileges. A normal user-owned workspace makes file changes and command execution simpler.

## Check the current folder in a terminal

Before running project commands, confirm where the terminal is:

```text
pwd
```

On Windows PowerShell, `Get-Location` also prints the current directory. Move into the folder you intend to use before installing or running commands. Many command errors happen because the shell is in the wrong directory.

## Environment variables and secrets

Applications often need configuration values such as a database name or email password. Keep development values separate from production values. Do not put private passwords in a PHP file that will be committed to a shared repository. The configuration chapters will show how environment files are used and protected.

## Exercise 1: Check PHP

Which command prints the PHP command-line version?

### Answer

Run `php --version` in a terminal.

## Exercise 2: PHP command is not found

`php --version` prints a message saying the command cannot be found. Name two things to check.

### Answer

1. Confirm PHP is installed.
2. Confirm the directory containing the PHP executable is included in the terminal's `PATH`.

Also reopen the terminal after changing `PATH`, since an already-open terminal may not have the updated environment.

## Exercise 3: Why check `php -m`?

What can `php -m` help you verify?

### Answer

It lists PHP extensions enabled for the PHP executable being used. This helps identify a missing database driver or other required extension.

## Coding challenge: Create an environment report

Write a small PHP script that prints the PHP version and whether two required extensions, `json` and `filter`, are loaded.

### Solution

```php
<?php

echo 'PHP version: ' . PHP_VERSION . PHP_EOL;

foreach (['json', 'filter'] as $extension) {
    $state = extension_loaded($extension) ? 'available' : 'missing';
    echo $extension . ': ' . $state . PHP_EOL;
}
```

Example output will depend on the PHP installation. The script checks the extensions used by the PHP process that runs the script. The framework's own requirements should still be checked separately.

## Key takeaways

- Verify PHP and Composer from the terminal before installing the application.
- The terminal, web server, and editor should work with the same project and PHP setup.
- PHP extensions are part of the runtime environment.
- Keep practice files in a user-owned workspace and keep secrets out of committed source code.
