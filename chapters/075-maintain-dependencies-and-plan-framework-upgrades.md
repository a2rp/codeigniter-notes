# Chapter 075 - Maintain Dependencies and Plan Framework Upgrades

## Keep dependency versions reproducible

Composer manages PHP dependencies. `composer.json` declares requirements and `composer.lock` records the resolved versions for repeatable installs. Commit the lock file for an application so local, CI, and production builds use the same dependency set.

Common commands include:

```text
composer install
composer validate
composer outdated
```

`composer update` resolves newer versions and changes the lock file; review and test that change before deployment. Do not run broad updates directly on production.

## Upgrade in small steps

Read the framework's migration notes for the version you are moving to, inspect deprecated APIs, update dependencies in a branch, and run the full test suite. Check PHP runtime compatibility, configuration changes, migrations, and third-party integrations. Upgrade one major boundary at a time when possible.

Keep dependencies needed only for development in the proper development section. Audit packages for maintenance, licensing, and security posture. Remove unused dependencies instead of allowing them to age unnoticed.

## Exercise 1: Lock file

Why commit `composer.lock` for an application?

### Answer

It records exact resolved package versions so the same build can be installed consistently.

## Exercise 2: Direct production update

Why is `composer update` on a live production server risky?

### Answer

It may resolve untested versions and alter the deployed dependency set unpredictably. Build and test a locked artifact before deployment.

## Exercise 3: Major upgrade

Should a major framework upgrade be merged without running tests because the app still opens locally?

### Answer

No. Startup alone does not verify routes, database behavior, authentication, or integrations. Run appropriate automated and smoke tests.

## Coding challenge: Safe dependency update

Outline a safe process to update one library used by the app.

### Solution

```text
1. Create a branch and identify the library's purpose and supported versions.
2. Update the version constraint and regenerate composer.lock locally.
3. Review the lock diff and package compatibility/security information.
4. Run unit, feature, and integration tests.
5. Build and deploy to staging, then smoke-test key flows.
6. Merge and deploy the reviewed locked build with a rollback plan.
```

## Key takeaways

- Lock application dependencies for reproducible builds.
- Review upgrades and test the application before release.
- Treat major framework upgrades as planned migrations, not blind package updates.
