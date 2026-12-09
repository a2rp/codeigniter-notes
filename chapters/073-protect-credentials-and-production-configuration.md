# Chapter 073 - Protect Credentials and Production Configuration

## Production readiness is intentional

Production settings should be explicit, protected, and reviewed. Use a production environment, correct base URL, dedicated database account with only needed privileges, secure session settings, and real service credentials stored outside the repository.

Do not enable detailed debug pages in public production. Configure logging to a protected destination with appropriate retention. Set trusted proxy behavior only for known reverse proxies. Confirm HTTPS is enforced at the edge and that application-generated secure cookies work behind the proxy.

## Check credentials and dependencies

- Use separate keys and databases for development, staging, and production.
- Limit database and cloud credentials to the permissions the app needs.
- Rotate secrets after exposure and have a revocation plan.
- Keep dependency versions locked and review security updates before deployment.
- Remove test accounts, sample data, and development-only tools from production.

Never print environment variables from a public health route. A health check should disclose only whether required services are available, not their addresses or credentials.

## Use a deployment checklist

Run migrations after backups/review, verify storage permissions, configure scheduled jobs and queues, and test rollback steps. Confirm the app can serve a safe error page when a dependency is unavailable.

## Exercise 1: Reuse dev key

Should the staging and production environments share the same signing secret?

### Answer

No. Use separate environment credentials so a compromise or test operation in one environment does not automatically compromise another.

## Exercise 2: Least privilege

Why should an application database user not have administrative privileges if it only reads and writes app tables?

### Answer

Least privilege limits damage if credentials are misused or the app is compromised.

## Exercise 3: Health endpoint

Should `/health` return the full database connection string?

### Answer

No. Return only safe status information; connection strings contain secrets and internal topology.

## Coding challenge: Production launch review

Write a short pre-launch check for secrets, debug settings, and database changes.

### Solution

```text
1. Confirm CI_ENVIRONMENT is production and debug output is disabled.
2. Confirm production secrets are injected securely and are not in Git.
3. Verify database user permissions and take a tested backup.
4. Review migrations and run them against the intended database only.
5. Check HTTPS, secure cookies, trusted proxy configuration, and storage permissions.
6. Verify logs, health status, rollback steps, and monitoring.
```

## Key takeaways

- Production credentials and configuration must be separate and protected.
- Apply least privilege and disable public debug output.
- Review database migration and rollback plans before release.
