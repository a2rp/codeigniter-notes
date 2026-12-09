# Chapter 078 - Build a Database-Backed News Application

## Project goal and data model

Build a small news site with article listing, category filtering, article detail, and an editorial workflow. Start with tables such as:

- `categories`: ID, unique slug, name.
- `articles`: ID, category ID, author ID, unique slug, title, summary, body, status, published time.

Use foreign keys and indexes for category/status/publish-time queries. Store a controlled status such as draft, scheduled, or published. Do not let public readers submit status or author ID when creating editorial content.

## Public listing and detail

The public query should include only published content whose time has arrived, ordered consistently and paginated. Category filters should be validated against a known slug. A detail route should return 404 when an article is not publicly available.

```php
$articles = $this->articleModel
    ->where('status', 'published')
    ->where('published_at <=', date('Y-m-d H:i:s'))
    ->orderBy('published_at', 'DESC')
    ->paginate(15);
```

Escape titles and summaries in views. If rich HTML is supported, sanitize with an allowlist. Use database transactions when creating an article and related metadata that must stay consistent.

## Editorial access and workflow

Require authentication for editorial routes and check roles/ownership on every operation. Validate title, slug, category, and content. Generate author identity from the authenticated session. Audit publishing actions and protect state-changing forms with CSRF controls.

## Exercises with answers

### Exercise 1: Public article filter

Which records should appear in a public news list?

**Answer:** Only published articles with a publication time that has arrived, filtered by any validated category and bounded with pagination.

### Exercise 2: Trusting author ID

Should the article form accept `author_id` from the browser as authoritative?

**Answer:** No. Derive the author ID from the authenticated identity on the server.

### Exercise 3: Status dropdown

Can any signed-in user publish articles simply because the form includes a Publish button?

**Answer:** No. The server must authorize the publish action according to editorial roles and record ownership.

## Coding challenge: Category filter

Design the query and behavior for `/news/category/technology`.

### Solution

```php
$category = $this->categoryModel->where('slug', $slug)->first();
if ($category === null) {
    throw \CodeIgniter\Exceptions\PageNotFoundException::forPageNotFound();
}

$articles = $this->articleModel
    ->where('category_id', $category['id'])
    ->where('status', 'published')
    ->where('published_at <=', date('Y-m-d H:i:s'))
    ->orderBy('published_at', 'DESC')
    ->paginate(15);
```

Include the category name and pagination links in the view. Test that drafts and future-scheduled articles never appear to public readers.

## Acceptance checklist

- Schema has useful constraints and indexes.
- Public readers see only available published articles.
- Editorial actions require authentication and authorization.
- Forms validate input and views safely render content.
- Tests cover category, detail, publication timing, and access rules.
