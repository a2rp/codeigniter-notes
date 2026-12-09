# Chapter 071 - Measure Performance and Identify Slow Queries

## Measure before optimizing

Performance work starts with a user-visible symptom and a measurement. Record response time, error rate, throughput, and resource use for a representative workload. Avoid optimizing code based only on a guess.

Common causes include an unindexed database query, loading too many records, repeated remote calls, large images, expensive template work, or a slow dependency. Use logs and profiling tools in a safe environment to locate the bottleneck.

## Optimize the actual bottleneck

- Paginate large lists and select only needed fields.
- Add indexes based on measured query patterns and verify query plans.
- Cache reusable data with a clear expiration and invalidation strategy.
- Move long work to a queue.
- Avoid N+1 queries by loading related data intentionally.
- Set timeouts and bounded retries for remote services.

Example: instead of loading an unbounded collection, use a page size:

```php
$page = max(1, (int) $this->request->getGet('page'));
$perPage = 20;
$courses = $this->courseModel->paginate($perPage, 'default', $page);
```

Validate query parameters and enforce a maximum page size. Paginating alone does not guarantee a query is efficient; inspect database indexes and execution plans.

## Exercise 1: Large table

An endpoint returns 100,000 records to display a page of 20. What should change?

### Answer

Fetch a bounded page (or cursor window) and return pagination metadata. Query only fields needed by the page.

## Exercise 2: Cache all user dashboards under one key

Could that improve speed safely?

### Answer

No. It can expose one user's data to another. Cache per trusted user/tenant context or avoid shared caching.

## Exercise 3: “Optimize” without metrics

Why is rewriting several functions before measuring risky?

### Answer

The actual bottleneck may be elsewhere, so the change adds complexity without improving the observed problem.

## Coding challenge: Bound page size

Accept a requested page size but keep it between 1 and 100, with a default of 20.

### Solution

```php
$requested = (int) $this->request->getGet('per_page');
$perPage = $requested > 0 ? min($requested, 100) : 20;
$page = max(1, (int) $this->request->getGet('page'));

$rows = $this->courseModel->paginate($perPage, 'default', $page);
```

For high-volume data, evaluate cursor pagination and add indexes that match filters/sorting, then measure again under representative load.

## Key takeaways

- Start with measurement and a reproducible workload.
- Bound queries, inspect indexes, and cache with safe invalidation.
- Re-measure after each targeted change.
