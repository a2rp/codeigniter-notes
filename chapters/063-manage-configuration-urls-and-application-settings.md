# Chapter 063 - Manage Configuration, URLs, and Application Settings

## Put settings in the right place

Configuration controls behavior that may differ by environment: base URL, cache handler, mail transport, upload limits, and feature flags. Keep stable defaults in configuration classes and environment-specific secrets outside version control.

CodeIgniter configuration classes are stored under `app/Config`. Use the framework's configuration services/helpers to access settings rather than hardcoding values throughout the application.

```php
$config = config('App');
$baseUrl = $config->baseURL;
```

Check the exact property names and override behavior for the installed version. Prefer injecting the specific setting into a service over having every class read global configuration independently.

## URLs and deployment paths

Use the framework's URL helpers and configured base URL to create links. Avoid hardcoded hostnames and filesystem paths. A site may be deployed behind a reverse proxy or at a subpath; configuration should reflect the actual deployment while proxy headers are trusted only from known infrastructure.

Keep URL values distinct from filesystem paths. A URL is for browsers; `WRITEPATH` and related constants represent server storage locations.

## Validate settings at startup

If an essential setting is missing, fail clearly during startup or health checks rather than producing obscure failures later. Do not expose the full configuration to a public diagnostic endpoint.

## Exercise 1: Hardcoded domain

Why is a link such as `https://dev.example.test/profile` hardcoded in a production view problematic?

### Answer

It points to the wrong host outside development and makes deployments brittle. Generate links using configured URL helpers.

## Exercise 2: URL versus path

Is `WRITEPATH . 'uploads'` a public URL?

### Answer

No. It is a server filesystem path. A private file should be delivered through an authorized handler or appropriate storage service.

## Exercise 3: Public diagnostics

Should an unauthenticated endpoint return every configuration value for debugging?

### Answer

No. Configuration may include secrets and internal topology. Provide a narrow health result that reveals only safe operational status.

## Coding challenge: Create a configured profile link

Build a profile URL using a framework helper, not a hardcoded hostname.

### Solution

```php
$profileUrl = site_url('members/' . rawurlencode((string) $memberId));
```

Use route/URL helpers that fit the application's routing and ensure identifiers are encoded. Authorization is still required when the profile is requested.

## Key takeaways

- Centralize settings and keep secrets in protected environment configuration.
- Generate URLs through helpers and distinguish them from filesystem paths.
- Expose only safe, minimal health information.
