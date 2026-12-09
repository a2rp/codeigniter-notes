# Chapter 074 - Deploy a CodeIgniter Application Safely

## Deployment moves a verified build

A deployment should promote a known build through environments. A typical pipeline installs locked dependencies, runs tests, creates an artifact, configures environment secrets, applies reviewed migrations, and makes the application available.

Do not edit live source files by hand as the normal release process. Use a repeatable deployment method so a second operator can reproduce the same result.

## Prepare the host

- Use a supported PHP runtime with required extensions.
- Configure the web server document root to the application's `public` directory.
- Keep writable directories writable by the application user only.
- Keep `.env`, logs, and uploads outside public web access.
- Configure HTTPS, backups, monitoring, and log rotation.

The exact server and runtime commands depend on the chosen hosting platform. Verify that the front controller is the only public entry and that hidden files cannot be downloaded.

## Release and rollback

Before release, run tests and review migrations. Back up data when needed. Use an atomic release/symlink or the platform's equivalent when possible. Check health after deployment and watch error rates. Define how to roll back code and how to handle database changes that are not backward-compatible.

Never roll back schema blindly if new code has already written data in a new format. Plan expand-and-contract migrations for changes that span releases.

## Exercise 1: Web root

Which application directory should normally be exposed as the web document root?

### Answer

The `public` directory, so application source, configuration, and writable data are not directly web-accessible.

## Exercise 2: Manual edits

Why are untracked edits directly on a live server risky?

### Answer

They cannot be reliably reproduced, reviewed, or rolled back, and the server may no longer match the tested source.

## Exercise 3: Schema rollback

Why can a database rollback be harder than rolling back application code?

### Answer

New code may already have written data the old schema/code cannot interpret. Data migrations require a compatibility and recovery plan.

## Coding challenge: Deployment checklist

Write a short release procedure for a small CodeIgniter app.

### Solution

```text
1. Build from a reviewed commit and install locked dependencies.
2. Run automated tests and package the artifact.
3. Inject environment-specific secrets and verify PHP/web-server settings.
4. Back up data and apply reviewed compatible migrations.
5. Switch traffic to the new release and run health/smoke checks.
6. Monitor errors and latency; roll back code if needed using the tested plan.
```

## Key takeaways

- Deploy a tested, repeatable build with environment-specific configuration.
- Expose only `public` and protect writable data and secrets.
- Plan migrations and rollback together.
