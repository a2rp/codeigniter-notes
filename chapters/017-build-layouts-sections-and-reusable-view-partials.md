# Chapter 017 - Build Layouts, Sections, and Reusable View Partials

## Avoid repeating the page shell

Most pages share a document structure: a title, navigation, content area, and footer. Copying that markup into every view makes updates slow and inconsistent. A layout stores the shared shell once, and each page fills named sections.

Create a layout at `app/Views/layouts/main.php`:

```php
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title><?= esc($title ?? 'Learning app') ?></title>
</head>
<body>
    <?= $this->include('layouts/navigation') ?>
    <main>
        <?= $this->renderSection('content') ?>
    </main>
    <footer>Learning app</footer>
</body>
</html>
```

The layout renders the `content` section supplied by a child view. Keep shared layout markup accessible and make sure each page has a useful title.

## Fill a section from a page

Create `app/Views/courses/index.php`:

```php
<?= $this->extend('layouts/main') ?>

<?= $this->section('content') ?>
    <h1><?= esc($title) ?></h1>
    <p>Browse lessons and choose a course to begin.</p>
<?= $this->endSection() ?>
```

The `extend()` call selects the layout. `section()` begins a named section and `endSection()` closes it. CodeIgniter combines the child view and layout when rendering.

## Reuse a partial

A partial is a small reusable view. For example, `app/Views/layouts/navigation.php` might contain:

```php
<nav aria-label="Main navigation">
    <a href="<?= esc(site_url('/')) ?>">Home</a>
    <a href="<?= esc(site_url('courses')) ?>">Courses</a>
</nav>
```

The layout includes it with `$this->include('layouts/navigation')`. Other useful partials include a flash-message region, pagination controls, a footer, or a course card. Pass data to a partial when it needs a value rather than relying on hidden global state.

## Use more than one section

A layout can render additional sections, such as a page-specific script area. Keep scripts needed by one page in a clearly named section rather than loading duplicate code on every page. Do not place untrusted text directly in a script block; use safe data encoding and the correct output context.

## Exercise 1: Identify the shared markup

Navigation and footer markup appear on every page. Where should they normally live?

### Answer

Put them in a shared layout or reusable partials included by the layout.

## Exercise 2: Match the section names

If a child view defines `section('content')`, what should the layout call to display it?

### Answer

The layout should call `$this->renderSection('content')`.

## Exercise 3: Choose a partial

You need the same accessible main navigation on 12 pages. Should you copy the navigation HTML into all 12 views?

### Answer

No. Put it in a navigation partial and include that partial through the shared layout. One change then updates all pages that use the layout.

## Coding challenge: Add a reusable course page

Create a child view that extends the main layout, displays a course title, and includes a list of lesson titles. Escape the dynamic text.

### Solution

```php
<?= $this->extend('layouts/main') ?>

<?= $this->section('content') ?>
    <h1><?= esc($course['title']) ?></h1>
    <?php if ($lessons === []): ?>
        <p>No lessons have been added yet.</p>
    <?php else: ?>
        <ul>
            <?php foreach ($lessons as $lesson): ?>
                <li><?= esc($lesson['title']) ?></li>
            <?php endforeach; ?>
        </ul>
    <?php endif; ?>
<?= $this->endSection() ?>
```

The controller passes `$course` and `$lessons` to the view. The shared layout supplies the document shell and navigation.

## Key takeaways

- Layouts hold the shared page shell; child views fill sections.
- Partials let you reuse small pieces of markup.
- Escape dynamic output in the correct HTML context.
- Shared layouts make consistent accessibility and navigation easier to maintain.
