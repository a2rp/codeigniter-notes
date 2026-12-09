# Chapter 033 - Create and Change Schemas with Migrations

## What a migration does

A migration describes a database structure change in code. It lets a team apply the same schema change in a predictable order instead of manually creating tables on every computer. Migration files are versioned with the application.

Use migrations for changes such as creating a table, adding a column, or adding an index. Review each migration before running it, especially when it alters or removes existing data.

## Generate and write a migration

Create a migration file from the project root:

```text
php spark make:migration CreateCourses
```

The generator creates a timestamped file under `app/Database/Migrations/`. A migration class can define `up()` for applying the change and `down()` for a reversible change:

```php
<?php

namespace App\Database\Migrations;

use CodeIgniter\Database\Migration;

class CreateCourses extends Migration
{
    public function up(): void
    {
        $this->forge->addField([
            'id' => [
                'type' => 'INT',
                'constraint' => 9,
                'unsigned' => true,
                'auto_increment' => true,
            ],
            'title' => [
                'type' => 'VARCHAR',
                'constraint' => 120,
            ],
            'created_at' => [
                'type' => 'DATETIME',
                'null' => true,
            ],
        ]);
        $this->forge->addKey('id', true);
        $this->forge->createTable('courses');
    }

    public function down(): void
    {
        $this->forge->dropTable('courses', true);
    }
}
```

The namespace or generated class structure may differ in a project template; keep the generator's namespace and filename. The table fields should reflect the application's data requirements.

## Run migrations carefully

Apply outstanding migrations with:

```text
php spark migrate
```

Check which environment and database group are active before running the command. A migration that drops or renames a column can cause data loss. Test migrations against a disposable database and plan a backup and rollback path before production changes.

## Change a schema with another migration

Do not casually edit an old migration that has already been applied by teammates or deployed. Create a new migration that adds the next change. This keeps the history understandable and lets each environment move forward consistently.

## Exercise 1: Which method runs first?

Which migration method applies the schema change: `up()` or `down()`?

### Answer

`up()` applies the change. `down()` describes how to reverse it when a rollback is appropriate.

## Exercise 2: Remove an applied migration?

A migration has already been applied on a teammate's machine. Should you edit it silently to change the table definition?

### Answer

Usually no. Add a new migration for the next change so the shared migration history remains consistent.

## Exercise 3: Before a production migration

Name two checks to do before a production migration that changes existing data.

### Answer

Test it on a copy or staging database, and make a verified backup with a rollback or recovery plan. Also confirm which environment and database the command will use.

## Coding challenge: Add a course status column

Write the core of a migration that adds a `status` column to the existing `courses` table with a default value of `draft`, then removes the column on rollback.

### Solution

```php
public function up(): void
{
    $fields = [
        'status' => [
            'type' => 'VARCHAR',
            'constraint' => 20,
            'default' => 'draft',
        ],
    ];

    $this->forge->addColumn('courses', $fields);
}

public function down(): void
{
    $this->forge->dropColumn('courses', 'status');
}
```

Before running this migration, confirm the current table shape and verify how the target database handles the default for existing rows. Test both `up()` and `down()` on a disposable database.

## Key takeaways

- Migrations store schema changes as ordered, reviewable code.
- Use `up()` to apply changes and `down()` for deliberate rollback behavior.
- Create a new migration for changes to an already-shared history.
- Test data-affecting migrations and confirm the target database before running them.
