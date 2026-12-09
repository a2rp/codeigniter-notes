# Chapter 084 - Follow the Syllabus and a Practical Study Plan

## Course syllabus

Study the 84 chapters in order. The sequence moves from framework foundations to realistic application work:

1. **Foundations and setup (001–010):** understand CodeIgniter, install a project, learn the request lifecycle, configure routes, and build a first response.
2. **Controllers and views (011–020):** organize actions, templates, layouts, forms, redirects, and reusable presentation.
3. **Forms and state (021–030):** validate input, protect forms, work with sessions and cookies, and manage request data safely.
4. **Data and models (031–042):** design tables, connect the database, use models/query builder, migrations, relationships, transactions, and pagination.
5. **APIs (043–050):** JSON responses, REST resources, CRUD, validation, status codes, authentication, authorization, CORS, and throttling.
6. **Application operations (051–064):** email, file storage, caching, logging, localization, Spark commands, services, events, modules, worker processes, configuration, and filters.
7. **Testing, security, and delivery (065–076):** isolated tests, unit/feature/database tests, debugging, performance, secure coding, production setup, deployment, dependencies, releases, and rollback.
8. **Practice and review (077–084):** build a blog, news application, REST API, secure upload dashboard; then review, quiz, glossary, and study plan.

## Four-week beginner plan

### Week 1: Build foundations

Study chapters 001–030. Set up a small app, add routes and views, and practice forms with validation. At the end, explain the journey from URL to response.

### Week 2: Work with data and APIs

Study chapters 031–050. Build a small database-backed resource and JSON endpoint. Test invalid input and ownership rules.

### Week 3: Operate safely

Study chapters 051–076. Add logging, file handling, configuration, tests, and a deployment plan. Use an isolated test database.

### Week 4: Complete projects and review

Build one project from chapters 077–080. Complete the solved review and quiz, then revisit any topic you cannot explain without notes.

## Daily practice routine

1. Read one chapter and trace every example.
2. Type the code rather than only copying it.
3. Attempt each exercise before reading the answer.
4. Change an example input and predict the output.
5. Commit a small working change and write down one question.
6. At the end of the week, build a feature without following the sample line by line.

## Capstone acceptance checklist

- Routes and filters are intentional and documented.
- Input is validated, output is safely rendered, and permissions are server-enforced.
- Database changes use migrations and queries are bounded.
- Tests cover normal behavior and important failure/denial cases.
- Secrets are kept out of version control.
- Deployment and rollback steps are written and tested.

## Exercises with answers

### Exercise 1: New learner order

Should a learner jump directly to deployment before understanding routes, forms, and data access?

**Answer:** Study foundations first. Deployment is easier to understand after the learner can trace and test the application request flow.

### Exercise 2: Explain understanding

What is a better sign of learning than merely finishing a chapter?

**Answer:** Being able to explain the idea, modify the example, and write a test that demonstrates the expected behavior.

### Exercise 3: Choose a capstone

Which project combines data, authorization, and testing well for a first capstone?

**Answer:** The task REST API in Chapter 079 is a good option because it exercises routes, validation, database access, ownership, and feature tests.

## Coding challenge: Make a weekly plan

Create a three-session plan for your next week of study.

### Solution

```text
Session 1: Study one concept chapter; type and modify each example.
Session 2: Solve the exercises before reading answers; write one additional test.
Session 3: Build a small feature using the concept, review errors, and commit the working result.
```

Adjust the pace to your schedule. Consistent practice and revisiting concepts matter more than rushing through the chapter count.

## Completion goal

After finishing this course, build one small CodeIgniter application from a blank project, explain its routes/data/security decisions, test its important flows, and deploy it using a documented configuration and rollback plan.
