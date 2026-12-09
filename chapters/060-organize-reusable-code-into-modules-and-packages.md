# Chapter 060 - Organize Reusable Code into Modules and Packages

## Organize by responsibility

As an application grows, grouping code by feature can make ownership clearer. A course feature might contain its controller, model, validation rules, views, and tests. CodeIgniter supports namespaced applications and can be configured for modular discovery through the project's routing and autoload setup.

A simple structure idea:

```text
app/
  Modules/
    Courses/
      Controllers/
      Models/
      Views/
      Tests/
```

This is a design choice, not a required directory layout. Configure namespaces, routes, and view discovery deliberately. Start with the normal app structure if modularity adds more complexity than value.

## Reusable package boundaries

A package is useful when code is genuinely reusable across applications or needs independent release/versioning. A package should define its dependencies, public API, configuration, and tests. Avoid turning every small helper into a package; versioning and compatibility have a maintenance cost.

Keep framework-specific integration at the boundary and business rules testable. Never copy credentials or deployment secrets into a package. Document how an application registers package routes and configuration.

## Exercise 1: Module or package?

A group of controllers used only in one application belongs in a separate public package by default. Is that necessary?

### Answer

No. A feature module inside the application may be simpler. A package is useful when there is real cross-project reuse or independent distribution need.

## Exercise 2: Hidden discovery

What should be checked after moving a controller into a new namespace?

### Answer

Check autoloading, route targets, filters, view lookup, and tests. A directory move alone does not guarantee framework discovery.

## Exercise 3: Package dependency

Why declare package dependencies explicitly?

### Answer

So consuming applications can resolve compatible versions and understand what the package requires instead of relying on accidental local installs.

## Coding challenge: Plan a billing module

Propose a maintainable feature layout for billing with controllers, business logic, views, and tests.

### Solution

```text
Billing/
  Controllers/Invoices.php
  Services/InvoiceService.php
  Models/InvoiceModel.php
  Views/invoices/list.php
  Tests/InvoiceServiceTest.php
```

Register the namespace and routes according to the project's configuration, then add a test proving the application can resolve the controller and service. Keep payment credentials in deployment configuration, not module files.

## Key takeaways

- Organize code where boundaries make the application easier to understand.
- Configure autoloading and routes when introducing modules.
- Publish packages only when the reuse and release benefits justify maintenance cost.
