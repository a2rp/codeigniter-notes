# Chapter 064 - Build Reusable Filters for Request Policies

## Filters run around requests

CodeIgniter filters can run before and/or after a controller. They are useful for cross-cutting policies such as authentication, CSRF handling, maintenance mode, or adding safe response headers. They help apply a rule consistently to a set of routes.

A filter implements the framework filter interface and is registered in `app/Config/Filters.php`. Conceptual structure:

```php
class RequireMember implements FilterInterface
{
    public function before(RequestInterface $request, $arguments = null)
    {
        if (! service('auth')->isAuthenticated()) {
            return redirect()->to('/sign-in');
        }
    }

    public function after(RequestInterface $request, ResponseInterface $response, $arguments = null)
    {
        return $response;
    }
}
```

Implement method signatures and response behavior according to the installed CodeIgniter version. API filters should generally return JSON errors instead of redirecting browsers to an HTML sign-in page.

## Attach filters deliberately

Apply filters to the intended route groups and methods. Test protected and public routes, including nested routes and error cases. Avoid relying only on global filters when an exception list could accidentally expose a sensitive route. Filter order matters when one filter depends on work done by another.

Filters do not replace authorization checks on individual resources. A member may be authenticated and still lack access to a particular record.

## Exercise 1: Best filter concern

Is “ensure a member is signed in” a reasonable filter responsibility?

### Answer

Yes. It is a request-wide policy that can be consistently applied to protected routes.

## Exercise 2: Resource ownership

Can a generic signed-in filter alone prove a user owns document 42?

### Answer

No. The application must check authorization for that specific document, usually in a policy or service after loading/scoping the resource.

## Exercise 3: API behavior

What should an API authentication filter return for a missing token?

### Answer

Usually a `401` response with the API's consistent JSON error shape, rather than a browser-oriented redirect.

## Coding challenge: Add a maintenance filter

Describe a filter that blocks writes while maintenance is active but allows a health route.

### Solution

```text
before(request):
  if maintenance is disabled: continue
  if route is the explicitly public health check: continue
  if request method is GET or HEAD and the route is approved read-only: continue
  return 503 with a safe maintenance response
```

Register the filter for the intended route group, keep its allowlist small, and test all allowed exceptions and blocked write methods.

## Key takeaways

- Filters are useful for shared request policies.
- Register them with clear route scope and order.
- Keep resource-specific authorization in policy-aware application logic.
