# Chapter 053 - Cache Pages and Expensive Data Safely

## Why cache?

Caching keeps a reusable result for a period so the application does not repeat expensive work on every request. It can reduce database load and improve response time. Cached data can become stale, so choose what is safe to reuse and how it will be refreshed.

CodeIgniter exposes a Cache service:

```php
$cache = service('cache');
$key = 'public:featured-courses:v1';
$courses = $cache->get($key);

if ($courses === null) {
    $courses = $this->courseModel->getFeatured(10);
    $cache->save($key, $courses, 300); // five minutes
}
```

Use namespaced keys and include a version when the cached shape changes. Confirm the selected cache handler and its storage behavior in the deployment environment.

## Cache invalidation and private data

When an update changes cached data, delete or refresh the related key. If a cached value depends on the current user, tenant, permissions, or locale, include that context in the key or avoid sharing the entry. A missing context in the key can leak one user's content to another.

Do not cache secrets or permission-sensitive responses in a shared public cache. Set a reasonable expiration and plan for a cache miss. The database remains the source of truth.

## Exercise 1: Cache duration

Would a five-minute cache be suitable for a public list of featured courses that changes a few times per day?

### Answer

It may be reasonable if the product accepts up to five minutes of staleness and updates invalidate the cache when necessary.

## Exercise 2: User-specific key

Two users have different dashboards. What can go wrong if both use the cache key `dashboard`?

### Answer

One user may receive the other's data. Use a key that includes a trusted user or tenant identifier, and enforce authorization regardless.

## Exercise 3: Cache as source of truth

Should the application rely on cached data as the only copy of a customer record?

### Answer

No. A cache may expire or be cleared. Persist authoritative data in the database or other durable store.

## Coding challenge: Cache public category data

Fetch categories from the model once per five-minute window and store them under a versioned key.

### Solution

```php
$cache = service('cache');
$key = 'catalog:categories:v1';
$categories = $cache->get($key);

if ($categories === null) {
    $categories = $this->categoryModel->orderBy('name', 'ASC')->findAll();
    $cache->save($key, $categories, 300);
}

return $this->response->setJSON(['data' => $categories]);
```

When category data changes, remove the key with `$cache->delete($key)` so readers do not wait for the full expiry period.

## Key takeaways

- Cache expensive results that can tolerate defined staleness.
- Include user/tenant context when data is private or personalized.
- Invalidate on changes and keep durable storage authoritative.
