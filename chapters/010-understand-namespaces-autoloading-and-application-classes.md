# Chapter 010 - Understand Namespaces, Autoloading, and Application Classes

## What a namespace solves

A namespace groups related PHP classes and helps avoid name conflicts. Two packages can each define a class called `Logger` without colliding if they use different namespaces.

```php
namespace App\Controllers;

class Courses extends BaseController
{
    // Controller methods go here.
}
```

The fully qualified class name is `App\Controllers\Courses`. In a CodeIgniter application, a class namespace commonly corresponds to a folder path under `app/`.

## How autoloading works

Autoloading lets PHP load a class when the code first uses it, instead of requiring every class file by hand. Composer and the framework use autoload rules to find classes.

For example, this file:

```text
app/Models/CourseModel.php
```

can declare:

```php
<?php

namespace App\Models;

use CodeIgniter\Model;

class CourseModel extends Model
{
    protected $table = 'courses';
}
```

A controller can import and use the model:

```php
<?php

namespace App\Controllers;

use App\Models\CourseModel;

class Courses extends BaseController
{
    public function index(): string
    {
        $model = new CourseModel();
        $courses = $model->findAll();

        return view('courses/index', ['courses' => $courses]);
    }
}
```

The `use` statement gives the class a shorter name inside the current file. It does not include a PHP file directly; the autoloader resolves the class.

## Class names and file names

Keep class names and file names consistent. If a class is named `CourseModel`, use a matching file name such as `CourseModel.php`. Follow the project's casing exactly, especially when deploying to a case-sensitive filesystem. A name that works on one computer can fail on another if capitalization differs.

## Common mistakes

- Forgetting the namespace at the top of a class file.
- Importing the wrong class with `use`.
- Naming a file with casing that does not match its class.
- Placing a class outside an autoloaded namespace.
- Running code from a partially installed project where Composer dependencies are missing.

When PHP reports “class not found,” check the class name, namespace, file path, file name, and autoloader configuration in that order.

## Exercise 1: Find the class name

A file at `app/Controllers/Reports.php` declares `namespace App\Controllers;` and `class Reports`. What is its fully qualified name?

### Answer

`App\Controllers\Reports`.

## Exercise 2: Import the model

A model is declared as `App\Models\CourseModel`. What `use` statement can a controller write?

### Answer

```php
use App\Models\CourseModel;
```

## Exercise 3: Diagnose a class-not-found error

The class is `App\Models\CourseModel`, but the file is named `coursemodel.php`. What is a likely improvement?

### Answer

Rename the file to `CourseModel.php` and confirm the namespace is `App\Models`. Matching class and file casing avoids autoloading failures, especially on case-sensitive systems.

## Coding challenge: Create a reusable label class

Create a class called `LessonLabel` in the `App\Libraries` namespace with a method that formats a lesson title and duration. Show how a controller imports and uses it.

### Solution

File `app/Libraries/LessonLabel.php`:

```php
<?php

namespace App\Libraries;

class LessonLabel
{
    public function format(string $title, int $minutes): string
    {
        return $title . ' - ' . $minutes . ' minutes';
    }
}
```

Controller usage:

```php
namespace App\Controllers;

use App\Libraries\LessonLabel;

class Lessons extends BaseController
{
    public function preview(): string
    {
        $label = new LessonLabel();

        return $label->format('Routing basics', 15);
    }
}
```

Because the class is under the application's `App` namespace, the project autoloader can locate it when the controller uses the class name.

## Key takeaways

- Namespaces organize classes and prevent name collisions.
- Autoloading finds class files when they are used.
- Keep namespace, folder path, file name, and class name consistent.
- Use `use` to import a class rather than manually including its file.
