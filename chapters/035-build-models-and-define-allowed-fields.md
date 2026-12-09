# Chapter 035 - Build Models and Define Allowed Fields

## What a model does

A model represents an application data source and provides a place for common database operations. CodeIgniter's `Model` class can handle routine table access, CRUD operations, validation integration, and other data features. A model does not automatically understand every business rule in your product; you still define which data may be stored and how it is used.

## Create a model

Create `app/Models/CourseModel.php`:

```php
<?php

namespace App\Models;

use CodeIgniter\Model;

class CourseModel extends Model
{
    protected $table = 'courses';
    protected $primaryKey = 'id';
    protected $returnType = 'array';
    protected $allowedFields = ['title', 'slug', 'status'];
    protected $useTimestamps = true;
}
```

The table and field names must match the migration. The primary key identifies a row. The return type controls whether retrieved rows are returned as arrays or objects. Enable timestamps only when the table has the expected timestamp columns.

## Why allowed fields matter

`allowedFields` is a mass-assignment safeguard. It limits which fields are accepted by model insert and update operations. For example, if a request contains `is_admin`, that field should not be accepted when creating a course.

```php
$courseModel->insert([
    'title' => 'PHP Basics',
    'slug' => 'php-basics',
    'status' => 'draft',
    'is_admin' => true,
]);
```

If `is_admin` is not in `allowedFields`, the model should not persist it through the allowed-field mechanism. Do not put every database column into the allowlist automatically. Add only values the application intends to accept from that operation, and check authorization separately.

## Keep model rules clear

Models can define validation rules that apply to stored data:

```php
protected $validationRules = [
    'title' => 'required|min_length[3]|max_length[120]',
    'slug' => 'required|alpha_dash|is_unique[courses.slug,id,{id}]',
];
```

The exact unique-rule syntax must match the installed validation version and table schema. For update operations, test the rule with the current row ID so a record does not conflict with itself.

## Exercise 1: Pick allowed fields

Which fields should a course model normally allow from a create form: `title`, `slug`, or `is_admin`?

### Answer

Allow `title` and `slug` if the application permits the user to submit them. Do not allow `is_admin` in a course form. Authorization and privileged account changes must be handled separately.

## Exercise 2: Match timestamp configuration

Should `$useTimestamps = true` be enabled if the table does not contain the timestamp columns the model expects?

### Answer

No. The schema and model settings must agree. Add the expected timestamp fields in a migration or leave automatic timestamp handling disabled.

## Exercise 3: Are allowed fields authorization?

Does limiting a model to `title` and `slug` prove that the current user may edit a course?

### Answer

No. Allowed fields limit data assignment. The application must still authenticate the user and check permission to edit that course.

## Coding challenge: Define a lesson model

Create a model for a `lessons` table with an integer `id`, string `title`, a `course_id`, a `position`, and timestamp columns. Allow only the three editable fields.

### Solution

```php
namespace App\Models;

use CodeIgniter\Model;

class LessonModel extends Model
{
    protected $table = 'lessons';
    protected $primaryKey = 'id';
    protected $returnType = 'array';
    protected $allowedFields = ['course_id', 'title', 'position'];
    protected $useTimestamps = true;
}
```

The migration must create `created_at` and `updated_at` columns if automatic timestamps are enabled. The controller must verify that the current user may add the lesson to the selected course.

## Key takeaways

- A model provides a focused interface to application data.
- Match table, key, return type, fields, and timestamps to the schema.
- Use `allowedFields` to limit mass assignment.
- Field allowlists do not replace authorization or business rules.
