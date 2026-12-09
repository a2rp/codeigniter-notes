# CodeIgniter Notes

A beginner-friendly, chapter-based learning path for building PHP web applications with CodeIgniter 4. The course moves from setup and the MVC request flow through routing, forms, databases, APIs, security, testing, deployment, and practical projects. Every chapter includes explanations, examples, exercises with answers, and a solved coding challenge or guided project.

This repository contains 84 completed learning chapters. Work through the chapters in order, practice the examples locally, and adapt framework-specific details to the CodeIgniter version installed in your project.

## Who these notes are for

These notes are for learners who know basic computer use and want to build structured PHP web applications. Familiarity with PHP, HTML, and SQL is helpful, but the early chapters introduce the framework and its main ideas before database-heavy work.

## What you will learn

- Set up a CodeIgniter 4 project and understand its folders, configuration, and request lifecycle.
- Build routes, controllers, views, forms, validation rules, and reusable page layouts.
- Store application data with models, migrations, seeds, and database queries.
- Create JSON endpoints and REST APIs with authentication and authorization.
- Handle uploads, sessions, email, caching, logs, and application errors.
- Test, secure, debug, and deploy a CodeIgniter application.
- Practice the concepts in guided projects and review chapters.

## Before you begin

- PHP version compatible with the CodeIgniter release used in your project.
- Composer for creating and managing application dependencies.
- A local database for the database chapters.
- A code editor and terminal.
- Basic PHP, HTML, and SQL knowledge will make the examples easier to follow.

Framework requirements and APIs can change between releases. Lessons should state the CodeIgniter version they target, and examples should be checked against the version installed in the learner project.

## How to study

1. Begin with Chapter 001 and follow the chapters in order.
2. Run examples in a small practice application and change one thing at a time.
3. Try each exercise before reading its answer.
4. Complete the coding challenge and compare your result with the worked solution.
5. Use a local practice database and sample data while learning.
6. Finish with the project chapters, then revisit the review and study-plan chapters.

## Chapter map

Each link opens a completed lesson. Chapters 077–080 are guided projects; Chapters 081–084 contain review exercises, a solved quiz, a glossary, and a practical study plan.

### Foundations and setup

- [Chapter 1 - Start the CodeIgniter learning roadmap](chapters/001-start-the-codeigniter-learning-roadmap.md)
- [Chapter 2 - Understand CodeIgniter and the role of a PHP framework](chapters/002-understand-codeigniter-and-the-role-of-a-php-framework.md)
- [Chapter 3 - Understand MVC and the request-response lifecycle](chapters/003-understand-mvc-and-the-request-response-lifecycle.md)
- [Chapter 4 - Review the PHP knowledge needed for CodeIgniter](chapters/004-review-the-php-knowledge-needed-for-codeigniter.md)
- [Chapter 5 - Prepare PHP, Composer, and a local development environment](chapters/005-prepare-php-composer-and-a-local-development-environment.md)
- [Chapter 6 - Create a CodeIgniter application with Composer](chapters/006-create-a-codeigniter-application-with-composer.md)
- [Chapter 7 - Run the application and explore the Spark CLI](chapters/007-run-the-application-and-explore-the-spark-cli.md)
- [Chapter 8 - Explore the application folder structure](chapters/008-explore-the-application-folder-structure.md)
- [Chapter 9 - Configure application settings and environment files](chapters/009-configure-application-settings-and-environment-files.md)
- [Chapter 10 - Understand namespaces, autoloading, and application classes](chapters/010-understand-namespaces-autoloading-and-application-classes.md)

### Routing, controllers, and views

- [Chapter 11 - Define explicit routes for application pages](chapters/011-define-explicit-routes-for-application-pages.md)
- [Chapter 12 - Use HTTP methods, route names, and route groups](chapters/012-use-http-methods-route-names-and-route-groups.md)
- [Chapter 13 - Pass route parameters and add constraints](chapters/013-pass-route-parameters-and-add-constraints.md)
- [Chapter 14 - Build controllers and controller methods](chapters/014-build-controllers-and-controller-methods.md)
- [Chapter 15 - Choose the right controller responsibilities](chapters/015-choose-the-right-controller-responsibilities.md)
- [Chapter 16 - Create and render views with dynamic data](chapters/016-create-and-render-views-with-dynamic-data.md)
- [Chapter 17 - Build layouts, sections, and reusable view partials](chapters/017-build-layouts-sections-and-reusable-view-partials.md)
- [Chapter 18 - Use helpers for URLs, forms, and common tasks](chapters/018-use-helpers-for-urls-forms-and-common-tasks.md)
- [Chapter 19 - Return redirects, status codes, and error pages](chapters/019-return-redirects-status-codes-and-error-pages.md)
- [Chapter 20 - Build RESTful resource routes and controllers](chapters/020-build-restful-resource-routes-and-controllers.md)

### Forms, validation, and user state

- [Chapter 21 - Read query strings, form data, and request headers](chapters/021-read-query-strings-form-data-and-request-headers.md)
- [Chapter 22 - Build accessible HTML forms with form helpers](chapters/022-build-accessible-html-forms-with-form-helpers.md)
- [Chapter 23 - Validate form input with built-in rules](chapters/023-validate-form-input-with-built-in-rules.md)
- [Chapter 24 - Create reusable and custom validation rules](chapters/024-create-reusable-and-custom-validation-rules.md)
- [Chapter 25 - Display field errors and preserve safe form values](chapters/025-display-field-errors-and-preserve-safe-form-values.md)
- [Chapter 26 - Protect forms with CSRF tokens](chapters/026-protect-forms-with-csrf-tokens.md)
- [Chapter 27 - Accept and validate uploaded files](chapters/027-accept-and-validate-uploaded-files.md)
- [Chapter 28 - Limit file types, sizes, names, and upload locations](chapters/028-limit-file-types-sizes-names-and-upload-locations.md)
- [Chapter 29 - Store user state with sessions and flash data](chapters/029-store-user-state-with-sessions-and-flash-data.md)
- [Chapter 30 - Work with cookies and safe cookie settings](chapters/030-work-with-cookies-and-safe-cookie-settings.md)

### Database and models

- [Chapter 31 - Configure database connections for each environment](chapters/031-configure-database-connections-for-each-environment.md)
- [Chapter 32 - Connect CodeIgniter to a local practice database](chapters/032-connect-codeigniter-to-a-local-practice-database.md)
- [Chapter 33 - Create and change schemas with migrations](chapters/033-create-and-change-schemas-with-migrations.md)
- [Chapter 34 - Seed a database with repeatable sample data](chapters/034-seed-a-database-with-repeatable-sample-data.md)
- [Chapter 35 - Build models and define allowed fields](chapters/035-build-models-and-define-allowed-fields.md)
- [Chapter 36 - Create and retrieve records with model CRUD](chapters/036-create-and-retrieve-records-with-model-crud.md)
- [Chapter 37 - Update and delete records safely](chapters/037-update-and-delete-records-safely.md)
- [Chapter 38 - Build queries with the Query Builder](chapters/038-build-queries-with-the-query-builder.md)
- [Chapter 39 - Use parameterized SQL for custom queries](chapters/039-use-parameterized-sql-for-custom-queries.md)
- [Chapter 40 - Combine tables with joins and relationships](chapters/040-combine-tables-with-joins-and-relationships.md)
- [Chapter 41 - Protect multi-step changes with transactions](chapters/041-protect-multi-step-changes-with-transactions.md)
- [Chapter 42 - Add pagination, timestamps, callbacks, and soft deletes](chapters/042-add-pagination-timestamps-callbacks-and-soft-deletes.md)

### APIs, authentication, and integrations

- [Chapter 43 - Return JSON and build consistent API responses](chapters/043-return-json-and-build-consistent-api-responses.md)
- [Chapter 44 - Design REST endpoints and resource URLs](chapters/044-design-rest-endpoints-and-resource-urls.md)
- [Chapter 45 - Implement API create, read, update, and delete flows](chapters/045-implement-api-create-read-update-and-delete-flows.md)
- [Chapter 46 - Validate API input and report useful errors](chapters/046-validate-api-input-and-report-useful-errors.md)
- [Chapter 47 - Use status codes, headers, and content negotiation](chapters/047-use-status-codes-headers-and-content-negotiation.md)
- [Chapter 48 - Protect API endpoints with authentication](chapters/048-protect-api-endpoints-with-authentication.md)
- [Chapter 49 - Add authorization checks for roles and ownership](chapters/049-add-authorization-checks-for-roles-and-ownership.md)
- [Chapter 50 - Apply CORS rules and request throttling](chapters/050-apply-cors-rules-and-request-throttling.md)
- [Chapter 51 - Send email and manage delivery failures](chapters/051-send-email-and-manage-delivery-failures.md)
- [Chapter 52 - Manage application files and safe storage paths](chapters/052-manage-application-files-and-safe-storage-paths.md)
- [Chapter 53 - Cache pages and expensive data safely](chapters/053-cache-pages-and-expensive-data-safely.md)
- [Chapter 54 - Log events and handle application errors](chapters/054-log-events-and-handle-application-errors.md)

### Application features and extension

- [Chapter 55 - Format dates, times, and localized messages](chapters/055-format-dates-times-and-localized-messages.md)
- [Chapter 56 - Create Spark commands for everyday development](chapters/056-create-spark-commands-for-everyday-development.md)
- [Chapter 57 - Build a custom command-line task](chapters/057-build-a-custom-command-line-task.md)
- [Chapter 58 - Use services, factories, and dependency boundaries](chapters/058-use-services-factories-and-dependency-boundaries.md)
- [Chapter 59 - Respond to application events and lifecycle hooks](chapters/059-respond-to-application-events-and-lifecycle-hooks.md)
- [Chapter 60 - Organize reusable code into modules and packages](chapters/060-organize-reusable-code-into-modules-and-packages.md)
- [Chapter 61 - Understand worker mode and long-running requests](chapters/061-understand-worker-mode-and-long-running-requests.md)
- [Chapter 62 - Configure multiple environments and secrets](chapters/062-configure-multiple-environments-and-secrets.md)
- [Chapter 63 - Manage configuration, URLs, and application settings](chapters/063-manage-configuration-urls-and-application-settings.md)
- [Chapter 64 - Build reusable filters for request policies](chapters/064-build-reusable-filters-for-request-policies.md)

### Testing, security, and deployment

- [Chapter 65 - Set up the test environment and test commands](chapters/065-set-up-the-test-environment-and-test-commands.md)
- [Chapter 66 - Write unit tests for application logic](chapters/066-write-unit-tests-for-application-logic.md)
- [Chapter 67 - Test controllers and HTTP responses](chapters/067-test-controllers-and-http-responses.md)
- [Chapter 68 - Test database behavior with migrations and fixtures](chapters/068-test-database-behavior-with-migrations-and-fixtures.md)
- [Chapter 69 - Use mocks, stubs, and test data factories](chapters/069-use-mocks-stubs-and-test-data-factories.md)
- [Chapter 70 - Debug requests and inspect application behavior](chapters/070-debug-requests-and-inspect-application-behavior.md)
- [Chapter 71 - Measure performance and identify slow queries](chapters/071-measure-performance-and-identify-slow-queries.md)
- [Chapter 72 - Secure output, input, sessions, and database access](chapters/072-secure-output-input-sessions-and-database-access.md)
- [Chapter 73 - Protect credentials and production configuration](chapters/073-protect-credentials-and-production-configuration.md)
- [Chapter 74 - Deploy a CodeIgniter application safely](chapters/074-deploy-a-codeigniter-application-safely.md)
- [Chapter 75 - Maintain dependencies and plan framework upgrades](chapters/075-maintain-dependencies-and-plan-framework-upgrades.md)
- [Chapter 76 - Prepare a release checklist and rollback plan](chapters/076-prepare-a-release-checklist-and-rollback-plan.md)

### Projects and review

- [Chapter 77 - Build a beginner blog with pages and reusable layouts](chapters/077-build-a-beginner-blog-with-pages-and-reusable-layouts.md)
- [Chapter 78 - Build a database-backed news application](chapters/078-build-a-database-backed-news-application.md)
- [Chapter 79 - Build a tested REST API for a simple resource](chapters/079-build-a-tested-rest-api-for-a-simple-resource.md)
- [Chapter 80 - Build a secure file upload dashboard](chapters/080-build-a-secure-file-upload-dashboard.md)
- [Chapter 81 - Review CodeIgniter concepts with solved exercises](chapters/081-review-codeigniter-concepts-with-solved-exercises.md)
- [Chapter 82 - Check understanding with a solved quiz](chapters/082-check-understanding-with-a-solved-quiz.md)
- [Chapter 83 - Use a glossary of CodeIgniter and web terms](chapters/083-use-a-glossary-of-codeigniter-and-web-terms.md)
- [Chapter 84 - Follow the syllabus and a practical study plan](chapters/084-follow-the-syllabus-and-a-practical-study-plan.md)

## License

These learning notes are distributed under the MIT License. See [LICENSE](LICENSE) for the license text.

## Progress

- Completed chapters: 84 of 84
- Chapter files: all contain learning material, examples, exercises with answers, and solved challenges or project solutions.
- Repository status: complete; each chapter was committed and pushed individually.
