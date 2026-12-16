# Overriding endpoint registration

This page shows how to choose yourself which methods become endpoints, and how to register an API service by hand. Most plugins never need it: [registering the service in your manager](03_Registering_the_API_service.md) is enough.

## When to override

- You want only a fixed list of methods to be exposed, and no other method of the service to become an admin-ajax action.
- You need a second API service in the same plugin, or an API service outside of a plugin manager.
- You want to change how a REST route or an admin-ajax action is hooked.

## Exposing only a list of methods

`registerEndpoints()` handles the method names returned by the protected `listEndPoints()`. Override it to return an allowlist:

```php
<?php

namespace MyVendor\Plugin\Library\Service;

use WonderWp\Component\API\AbstractApiService;

class LibraryApiService extends AbstractApiService
{
    protected function listEndPoints()
    {
        // A method still needs #[WPApiEndpoint] or #[WPAjaxEndpoint] to actually be registered;
        // this just narrows which methods are even considered.
        return ['listBooks', 'deleteBook', 'searchBooks'];
    }

    // listBooks(), deleteBook(), searchBooks() and their callbacks...
}
```

Since `#[WPAjaxEndpoint]` is already opt-in, every other method is already out of `admin-ajax.php` without overriding anything. Overriding `listEndPoints()` is mostly useful to also exclude a method that *does* carry the attribute (temporarily disabling an action, say) without removing the attribute itself. Each name must be an existing method of the service, otherwise `registerEndpoints()` throws a `ReflectionException`.

## Registering a service by hand

`registerEndpoints()` only hooks callbacks, so you can call it on any `AbstractApiService` as long as it runs before `rest_api_init`. For a second service in a plugin, call it from your manager's `run()`:

```php
public function run()
{
    parent::run(); // registers the service of the `api` slot

    (new LibraryExportApiService($this))->registerEndpoints();
}
```

Give the second service its own short class name and its own namespace, so that its admin-ajax actions and REST routes don't collide with the first one. Don't call `registerEndpoints()` twice on the same service: every route and action would be hooked twice.

## Changing how endpoints are hooked

Three protected methods do the hooking, and can be overridden:

- `registerWPApiEndpoint(?WPApiNamespace $apiNamespaceAttribute, WPApiEndpoint $apiEndpointAttribute, $method)` hooks `register_rest_route()` on `rest_api_init`;
- `registerAdminEndpoint($className, $method, ?WPAjaxEndpoint $config = null)` hooks `wp_ajax_<ClassName>.<method>`, and `wp_ajax_nopriv_<ClassName>.<method>` only when `$config->public` is true; both call a closure that runs `authorizeAjaxEndpoint()` then `executeEndPoint($method)`;
- `authorizeAjaxEndpoint(string $action, WPAjaxEndpoint $config): bool` checks the nonce, then the capability, and calls `wp_die(-1, 403)` on failure.

For example, to add a rate limit on top of the nonce/capability check, override `authorizeAjaxEndpoint()`, call `parent::authorizeAjaxEndpoint($action, $config)` first, and only then apply your own check.

## Security considerations

- Since `#[WPAjaxEndpoint]` already decides what's exposed, `listEndPoints()` is rarely worth overriding on its own anymore — reach for it only to narrow further, not to restrict ajax exposure.
- If you override `registerAdminEndpoint()` or `authorizeAjaxEndpoint()`, keep calling (or re-implementing) the nonce and capability checks: see [Declaring admin-ajax actions](02_Declaring_admin_ajax_actions.md).
- If you override `registerWPApiEndpoint()`, keep a `permission_callback` on every route — the base implementation denies a route that has none, it doesn't default it to public.

## See also

- [Registering the API service](03_Registering_the_API_service.md) — the default behaviour you are overriding
- [Plugin manager](../../02_Creating_a_plugin/03_Plugin_architecture/04_Plugin_Manager.md) — `register()` and `run()`
- [Reference](90_Reference.md) — public API of `AbstractApiService`
