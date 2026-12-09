# Chapter 083 - Use a Glossary of CodeIgniter and Web Terms

| Term | Beginner-friendly meaning |
|---|---|
| Application | The complete program that handles requests and business rules. |
| Authentication | Verifying who a caller is. |
| Authorization | Deciding what an identified caller may do. |
| Cache | Temporary reusable data that can be regenerated. |
| Controller | Request-facing class that coordinates application work and a response. |
| CSRF | A browser attack pattern where a site is tricked into sending an unwanted state-changing request. |
| Dependency injection | Supplying a class with the collaborators it needs. |
| Environment | A configuration context such as development, test, staging, or production. |
| Event | A signal that an application action occurred. |
| Filter | Code that runs before/after request handling for shared policies. |
| Foreign key | A database constraint connecting a row to a related row. |
| HTTP | The request/response protocol used by browsers and APIs. |
| Idempotency | A property where repeating an operation has the same intended effect as doing it once. |
| Migration | A versioned change to database schema or structure. |
| Model | A class or layer that handles data access and related data rules. |
| MVC | Model-View-Controller, a way to separate data, presentation, and request coordination. |
| ORM | A tool that maps program objects and database records. |
| Pagination | Dividing a large collection into bounded pages or windows. |
| Query builder | An API that constructs database queries without hand-building SQL strings. |
| REST | A style of API design using resources, URLs, and HTTP methods predictably. |
| Route | A mapping from an HTTP method/path to request handling code. |
| Service | A focused class that performs an application task. |
| Session | Server-associated state maintained across browser requests, usually via a cookie. |
| Status code | A number that summarizes an HTTP response outcome. |
| Transaction | A group of database changes that succeed or roll back together. |
| Validation | Checking that input follows required type, format, and business rules. |
| View | A template that renders user-facing output. |
| XSS | Cross-site scripting: attacker-controlled content is interpreted as executable script in a browser. |

## Exercises with answers

### Exercise 1: Route or filter?

Which maps `/courses` to a controller, and which can check whether a user is signed in?

**Answer:** A route maps the path to a controller; a filter can apply the shared sign-in policy before the controller.

### Exercise 2: Authentication or authorization?

Checking whether a member may edit course 42 is which concept?

**Answer:** Authorization.

### Exercise 3: Migration or fixture?

Which changes database structure, and which supplies sample test data?

**Answer:** A migration changes structure; a fixture supplies known data for tests.

## Coding challenge: Explain a request path

Describe the journey of `POST /api/tasks` in one sentence using at least four glossary terms.

### Solution

A route maps the request to a controller, a filter can verify authentication, validation checks the input, a model/service stores authorized data, and the controller returns an HTTP status code with a JSON view/response.
