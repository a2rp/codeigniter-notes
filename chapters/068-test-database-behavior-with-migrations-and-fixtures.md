# Chapter 068 - Test Database Behavior with Migrations and Fixtures

## Use an isolated test database

Database tests verify that models, queries, and migrations work with a real test database. Use a dedicated database that can be reset safely. Never point cleanup routines at production.

The test should create only the records it needs, run the operation, and assert persisted results. Migrations let a new environment build the schema consistently; fixtures provide repeatable sample data.

```php
public function testCourseCanBeSavedAndLoaded(): void
{
    $model = model(CourseModel::class);
    $id = $model->insert(['title' => 'Database Basics'], true);

    $course = $model->find($id);

    $this->assertSame('Database Basics', $course['title']);
}
```

Configure the framework test database and transaction/reset strategy according to the project. Test that migrations can both apply cleanly and produce the expected schema.

## Fixtures and factories

Fixtures give tests known data, such as one active course and one archived course. Use unique values or reset state so tests do not depend on execution order. Avoid large shared fixtures that make each test's assumptions unclear.

Test database constraints and relationships too: required columns, unique keys, foreign keys, and soft-delete behavior. Use the same database engine as production where query behavior differs.

## Exercise 1: Test database selection

Why should a database test use an isolated database?

### Answer

Tests may insert, update, truncate, or delete records. Isolation prevents test operations from damaging real user data.

## Exercise 2: Unique email

What database behavior should a test cover when emails must be unique?

### Answer

Verify that the first insert succeeds and a second record with the same normalized email is rejected by application/database constraints as designed.

## Exercise 3: Migration drift

Why test migrations from an empty schema?

### Answer

It proves a fresh installation can build the expected database without depending on old local schema changes.

## Coding challenge: Test a required title

Write a database-test outline that confirms a course record cannot be saved without its required title.

### Solution

```php
public function testCourseRequiresTitle(): void
{
    $model = model(CourseModel::class);

    $result = $model->insert([]);

    $this->assertFalse($result);
    $this->assertArrayHasKey('title', $model->errors());
}
```

The exact return value depends on the model's validation configuration. Also keep a database NOT NULL constraint where appropriate; application validation alone is not a durable data-integrity boundary.

## Key takeaways

- Run DB tests only against an isolated test database.
- Build schema from migrations and use controlled fixtures.
- Verify validation and database constraints together.
