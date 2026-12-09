# Chapter 077 - Build a Beginner Blog with Pages and Reusable Layouts

## Project goal

Build a small blog that lists published posts, shows one post, and provides a not-found page. Keep post data in a database, use a model for reads, a controller for request flow, and reusable views for the page layout.

### Suggested fields

`posts`: `id`, `title`, `slug`, `body`, `status`, `published_at`, `created_at`, `updated_at`.

Add unique constraint for `slug`. Store only trusted status values such as `draft` and `published`.

## Build the list and detail pages

Model query concept:

```php
public function publishedPage(int $perPage = 10): array
{
    return $this->where('status', 'published')
        ->where('published_at <=', date('Y-m-d H:i:s'))
        ->orderBy('published_at', 'DESC')
        ->paginate($perPage);
}
```

The controller should pass a bounded page of posts to a view. For a detail route, look up by slug and return a 404 page if no published record exists. Never expose drafts through the public route.

```php
public function show(string $slug)
{
    $post = $this->postModel->publishedBySlug($slug);
    if ($post === null) {
        throw \CodeIgniter\Exceptions\PageNotFoundException::forPageNotFound();
    }

    return view('posts/show', ['post' => $post]);
}
```

## Reuse the layout and escape content

Create a shared layout with header/navigation/footer and insert each page's content through the framework's layout sections. Escape titles, excerpts, and body text if storing plain text. If supporting authored HTML, sanitize it with a deliberate allowlist before rendering; escaping alone would display markup as text.

```php
<h1><?= esc($post['title']) ?></h1>
<time datetime="<?= esc($post['published_at']) ?>"><?= esc($post['published_at']) ?></time>
<p><?= nl2br(esc($post['body'])) ?></p>
```

## Exercises with answers

### Exercise 1: Draft leak

What must the public post query filter?

**Answer:** It should return only posts with published status and a publish time that has arrived. Draft routes should require authorization.

### Exercise 2: Duplicate slug

What should happen if a new post uses an existing slug?

**Answer:** Validate uniqueness and enforce a database unique constraint. Return a useful form error rather than silently showing the wrong post.

### Exercise 3: Page size

Why paginate the homepage rather than loading every post?

**Answer:** It bounds database work and response size as the blog grows.

## Coding challenge: Post excerpt

Create an escaped excerpt with a maximum of 160 characters.

### Solution

```php
<?php
$plainText = trim(strip_tags($post['body']));
$excerpt = mb_substr($plainText, 0, 160);
?>
<p><?= esc($excerpt) ?><?= mb_strlen($plainText) > 160 ? '…' : '' ?></p>
```

For plain text storage, `strip_tags()` may be unnecessary; for HTML, sanitize content before storage/rendering and do not treat `strip_tags()` as a complete sanitizer.

## Acceptance checklist

- Published list is paginated and ordered predictably.
- Detail route handles missing slugs and never exposes drafts publicly.
- User-visible values are escaped and layout elements are reused.
- Tests cover list, detail, missing post, and draft visibility.
