# Chapter 015 - Choose the Right Controller Responsibilities

## Keep the controller as a coordinator

A controller is the traffic director for one request. It receives a request, calls the part of the application that owns the work, and returns the appropriate response. A short controller is easier to understand and test than a method that also builds SQL, performs complex calculations, and prints a complete page.

A useful flow for creating a course is:

```text
Controller receives POST /courses
  -> validate submitted title and description
  -> ask a model or service to create the course
  -> redirect to the course list with a success message
```

The controller coordinates this sequence. The model handles persistence. A service can hold a reusable application operation when that operation is more involved than a simple database call.

## A controller that does too much

This sketch mixes several jobs:

```php
public function create()
{
    $title = $_POST['title'];
    $db = new mysqli('localhost', 'user', 'password', 'school');
    $db->query("INSERT INTO courses (title) VALUES ('$title')");
    echo '<h1>Saved ' . $title . '</h1>';
}
```

Problems include direct access to raw input, credentials in source, unsafe SQL construction, no validation, and HTML embedded in the action. CodeIgniter provides request, validation, model, and view tools to handle these concerns more safely.

## A clearer controller outline

```php
public function create()
{
    $rules = [
        'title' => 'required|min_length[3]|max_length[120]',
    ];

    if (! $this->validate($rules)) {
        return view('courses/new', [
            'validation' => $this->validator,
        ]);
    }

    $this->courseModel->insert([
        'title' => trim((string) $this->request->getPost('title')),
    ]);

    return redirect()->to('/courses')
        ->with('message', 'Course created.');
}
```

This is a teaching outline. A complete controller needs a configured model property and must consider authorization and database errors. The point is to keep the action readable: validate, delegate the data operation, choose a response.

## When to use a service

Use a service when an operation has meaningful steps or is shared by multiple controllers. For example, publishing a course might check that lessons exist, update a publication timestamp, and write an audit event. That workflow can live in a `CoursePublishingService`; the controller still checks the request and returns a response.

Do not create a service for every single line of code. Add a class when it makes responsibilities clearer, improves reuse, or makes important logic easier to test.

## Keep presentation in the view

Controllers should pass data rather than create large HTML strings. A view can format the message and escape values:

```php
<h1><?= esc($course['title']) ?></h1>
<p><?= esc($course['description']) ?></p>
```

The view should not decide if the current user owns the course. Access checks belong in application logic before data is shown or changed.

## Exercise 1: Spot three problems

An action reads `$_POST` directly, concatenates the value into SQL, and prints HTML. Name three improvements.

### Answer

Use the framework request object and validate the submitted value, use a model or parameterized query instead of concatenating SQL, and render a view instead of mixing HTML into the controller.

## Exercise 2: Choose a service

An operation is used by both an admin controller and a scheduled command. It validates a course, publishes it, and records an audit event. Where could this shared workflow live?

### Answer

A dedicated service is a good fit because the operation has several steps and is shared by two entry points. Both the controller and command can call the same service.

## Exercise 3: Where does the ownership check go?

Before a controller allows a learner to delete a course, should ownership be checked in a view button or in server-side application logic?

### Answer

Check ownership in server-side application logic before the deletion. Hiding a button in a view improves the interface but does not protect the endpoint from a direct request.

## Coding challenge: Refactor the responsibilities

Describe and sketch a safer version of an action that accepts a course title, saves it, and shows confirmation. Keep request coordination in the controller, persistence in a model, and markup in a view.

### Solution

Controller outline:

```php
public function create()
{
    if (! $this->validate(['title' => 'required|min_length[3]|max_length[120]'])) {
        return view('courses/new', ['validation' => $this->validator]);
    }

    $this->courseModel->insert([
        'title' => trim((string) $this->request->getPost('title')),
    ]);

    return redirect()->to('/courses')->with('message', 'Course created.');
}
```

View outline:

```php
<h1><?= esc($course['title']) ?></h1>
```

The model performs the persistence using the framework's data layer. Before saving, the complete application should also check that the current user is allowed to create the course and handle a failed database operation.

## Key takeaways

- Controllers coordinate input, application work, and responses.
- Models and services keep data access and reusable workflows out of controllers.
- Views render and escape output; they do not enforce authorization.
- A good abstraction makes code clearer rather than merely adding more files.
