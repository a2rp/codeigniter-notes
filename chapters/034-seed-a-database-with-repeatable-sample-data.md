# Chapter 034 - Seed a Database with Repeatable Sample Data

## What a seeder does

A seeder inserts initial or practice records into a database. It is useful for creating sample courses, test categories, and other data needed to try an application. A seeder is not a substitute for a migration: migrations define the schema, while seeders add records.

Use sample information that does not contain personal data. Keep development and test seed data separate from real production records.

## Create a seeder

Generate a seeder from the project root:

```text
php spark make:seeder CourseSeeder
```

A seeder commonly looks like this:

```php
<?php

namespace App\Database\Seeds;

use CodeIgniter\Database\Seeder;

class CourseSeeder extends Seeder
{
    public function run(): void
    {
        $courses = [
            [
                'title' => 'PHP Basics',
                'slug' => 'php-basics',
                'status' => 'published',
            ],
            [
                'title' => 'Routing Practice',
                'slug' => 'routing-practice',
                'status' => 'draft',
            ],
        ];

        $this->db->table('courses')->insertBatch($courses);
    }
}
```

Run it against the intended local database:

```text
php spark db:seed CourseSeeder
```

The table and column names must match the migrations. Do not run a development seeder against production unless its behavior has been deliberately designed and reviewed for that environment.

## Make seeds predictable

An insert-only seeder can create duplicates if it runs more than once. Decide whether the seeder is a one-time setup, a disposable test-data generator, or a repeatable reference-data updater. For repeatable behavior, use stable unique keys and an explicit insert-or-update strategy supported by your database layer. Keep generated test data deterministic when tests depend on it.

## Use factories or fixture patterns in tests

For tests, create only the records required by each case. This makes a failure easier to understand than relying on a huge shared dataset. A test should clean up its database state or run in an isolated test database.

## Exercise 1: Migration or seeder?

Which defines a `courses` table: a migration or a seeder?

### Answer

A migration defines the table structure. A seeder adds records to the table.

## Exercise 2: Re-running insertBatch

What might happen if you run the same insert-only seeder repeatedly?

### Answer

It may insert duplicate sample rows or fail on a unique constraint. Design repeatable seed behavior or run it only against a reset practice database.

## Exercise 3: Choose safe seed data

Should a public example use a real customer's name, email, and purchase history as seed data?

### Answer

No. Use fictional sample data that does not expose personal information.

## Coding challenge: Seed two categories

Write a seeder that adds two fictional course categories using batch insertion.

### Solution

```php
class CategorySeeder extends Seeder
{
    public function run(): void
    {
        $categories = [
            ['name' => 'Programming', 'slug' => 'programming'],
            ['name' => 'Web Design', 'slug' => 'web-design'],
        ];

        $this->db->table('categories')->insertBatch($categories);
    }
}
```

The table and columns must already exist. If this seeder may be run multiple times, add a stable unique key and a safe strategy to avoid duplicate records.

## Key takeaways

- Migrations create or change tables; seeders add data.
- Use fictional sample data and a local or test database.
- Plan for what happens when a seeder runs more than once.
- Keep test data small, deterministic, and isolated.
