# Chapter 042 - Add Pagination, Timestamps, Callbacks, and Soft Deletes

## Paginate growing result sets

Returning every row from a growing table can make pages slow and large. Model pagination retrieves a bounded page of records and prepares navigation information:

```php
$courseModel = new \App\Models\CourseModel();
$courses = $courseModel
    ->where('status', 'published')
    ->orderBy('title', 'ASC')
    ->paginate(10);

return view('courses/index', [
    'courses' => $courses,
    'pager' => $courseModel->pager,
]);
```

The view can render page links:

```php
<?= $pager->links() ?>
```

Use a page size that fits the interface. If filtering is active, keep the filters when moving between pages so a user does not lose the current search.

## Add automatic timestamps

If a table has `created_at` and `updated_at` columns, a model can maintain them:

```php
protected $useTimestamps = true;
protected $createdField = 'created_at';
protected $updatedField = 'updated_at';
```

The migration and model property names must match. Do not accept timestamp values directly from an ordinary form; let trusted application code or the model manage them.

## Use callbacks for small repeatable transformations

Model callbacks run at specific points in a model operation. For example, a callback can normalize a slug before insert or update. Keep callbacks predictable and focused. A complex multi-step workflow is usually clearer in a service than hidden inside several callbacks.

```php
protected $beforeInsert = ['normalizeSlug'];
protected $beforeUpdate = ['normalizeSlug'];

protected function normalizeSlug(array $data): array
{
    if (isset($data['data']['slug'])) {
        $data['data']['slug'] = strtolower(trim($data['data']['slug']));
    }

    return $data;
}
```

Check the callback data shape and lifecycle expected by the installed framework version. Add tests to make sure the callback handles missing fields and does not alter unrelated data.

## Use soft deletes thoughtfully

Soft deletes mark a row as deleted rather than removing it immediately:

```php
protected $useSoftDeletes = true;
protected $deletedField = 'deleted_at';
```

The table needs a nullable `deleted_at` column. Normal model queries can omit soft-deleted rows. Soft deletion can support recovery, but it is not a backup and does not automatically remove personal information or files. Define retention and permanent cleanup rules.

## Exercise 1: Limit the page size

Why is `paginate(10)` often better than loading every course in a large catalog?

### Answer

It limits the number of records loaded and rendered per request, improving performance and usability as the catalog grows.

## Exercise 2: Match timestamp fields

Which database columns are expected by the default timestamp names when model timestamps are enabled?

### Answer

The common fields are `created_at` and `updated_at`, unless the model configuration names different fields.

## Exercise 3: Is soft delete a backup?

Does `deleted_at` guarantee the record can be recovered after database loss?

### Answer

No. Soft delete keeps a marked row in the database. A backup is a separate recovery mechanism.

## Coding challenge: Add pagination and soft-delete settings

Show a model configuration that uses the `courses` table, timestamps, and a `deleted_at` soft-delete field. Then show a controller query for 12 courses per page.

### Solution

Model:

```php
class CourseModel extends \CodeIgniter\Model
{
    protected $table = 'courses';
    protected $allowedFields = ['title', 'slug', 'status'];
    protected $useTimestamps = true;
    protected $useSoftDeletes = true;
    protected $deletedField = 'deleted_at';
}
```

Controller:

```php
$model = new CourseModel();
$courses = $model->orderBy('title', 'ASC')->paginate(12);

return view('courses/index', [
    'courses' => $courses,
    'pager' => $model->pager,
]);
```

The migration must create the timestamp columns and a nullable `deleted_at` column. Confirm that the page includes pagination links and that deleted records are not shown in the normal list.

## Key takeaways

- Pagination keeps result pages bounded.
- Automatic timestamps require matching schema columns.
- Use callbacks for small predictable transformations.
- Soft deletes are useful for recovery workflows but do not replace backups or retention policies.
