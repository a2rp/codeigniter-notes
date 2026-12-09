# Chapter 062 - Configure Multiple Environments and Secrets

## Keep environments separate

Development, testing, staging, and production need different settings. A local app may use a local database and verbose errors; production should use protected credentials, production services, and disabled debug output.

CodeIgniter supports environment-specific configuration and `.env` values. A local workflow might copy `env` to `.env`, then set values such as:

```text
CI_ENVIRONMENT = development
database.default.hostname = localhost
database.default.database = app_local
database.default.username = local_user
database.default.password = local_password
```

These are example local values only. Never commit actual passwords, API keys, signing secrets, or production `.env` files. Keep a safe template with variable names and placeholders if the project needs one.

## Protect and rotate secrets

Use the deployment platform's secret store or protected environment variables for production. Limit access to the people and services that need it. Rotate a credential if it was exposed, and update dependent services in a planned sequence. Do not paste secrets into issue trackers, logs, or screenshots.

## Verify the active environment

Before running migrations or sending email, verify the active environment and destination. Automated tests should use isolated test configuration and disposable data. Do not let development debug settings leak into production.

## Exercise 1: Commit a local password?

Should a developer commit `.env` containing a real local or production password?

### Answer

No. Keep secrets out of version control. Commit only a safe example/template without real credentials.

## Exercise 2: Production debug output

Why should detailed debug pages be disabled in production?

### Answer

They may reveal stack traces, paths, queries, environment data, or other details that help attackers.

## Exercise 3: Exposed key

What is the right response if an API key was accidentally pushed to a public repository?

### Answer

Revoke/rotate it immediately, inspect use where possible, remove it from current code and history as appropriate, and move the replacement into protected secret storage. Deleting a visible file alone does not make the old key safe.

## Coding challenge: Prepare environment settings

Write a safe checklist for deploying the same app to staging and production.

### Solution

```text
1. Provide each environment its own database and credentials.
2. Set the correct CI_ENVIRONMENT and base URL.
3. Configure mail, storage, and API keys using protected secret variables.
4. Disable debug output and verify error handling.
5. Run migrations only against the intended database after backup/review.
6. Confirm secrets and .env files are not tracked by Git.
7. Smoke-test health, login, and a representative read-only request.
```

## Key takeaways

- Separate configuration for development, testing, staging, and production.
- Never commit real secrets; rotate exposed credentials.
- Verify the active environment before any command that changes data.
