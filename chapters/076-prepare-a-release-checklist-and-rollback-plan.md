# Chapter 076 - Prepare a Release Checklist and Rollback Plan

## A release is a controlled change

A release combines application code, dependencies, configuration, database changes, and operational steps. Plan who deploys, how success is checked, and what action is taken if health degrades.

Before release:

- Review the changes and migration impact.
- Confirm backups and restore procedures for data that matters.
- Check environment variables and service availability.
- Run tests and identify a rollback decision point.
- Communicate a maintenance window if users may be affected.

## Design rollback before it is needed

Code rollback may be fast, but schema/data changes can make it unsafe. Prefer backward-compatible expand-and-contract changes: add the new column/behavior, deploy compatible code, migrate data, then remove old structures in a later release. Make background jobs and migrations safe to retry where possible.

Track release identifiers and keep logs/metrics available. A rollback should include instructions for code, configuration, and any data migration consequences. Do not restore a database backup as a casual first step; it can discard user changes made after the backup.

## Exercise 1: Column removal

Should a release immediately remove a database column while old application instances may still use it?

### Answer

No. Deploy compatible changes first, move usage, then remove the old column in a later coordinated release.

## Exercise 2: Rollback data restore

Why can restoring yesterday's full database backup be harmful after a release fails today?

### Answer

It may erase valid user changes made since the backup. Recovery must preserve or reconcile new data.

## Exercise 3: Health decision

What should trigger a rollback decision after deployment?

### Answer

Predefined health indicators such as elevated error rates, failed key flows, or sustained latency beyond agreed thresholds—not merely one transient warning.

## Coding challenge: Two-step schema release

Plan a safe release for renaming `display_name` to `full_name` while multiple app instances run.

### Solution

```text
Release A: Add full_name; keep display_name. New code reads full_name and temporarily writes both.
Backfill existing rows in bounded, restartable batches.
Release B: Confirm all instances use full_name, stop writing display_name, and monitor.
Release C: Remove display_name only after no code/job depends on it and rollback compatibility is understood.
```

## Key takeaways

- Plan deployment, health checks, and rollback together.
- Use backward-compatible schema changes across rolling releases.
- Protect user data when recovering from a failed release.
