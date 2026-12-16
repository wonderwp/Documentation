# Declaring REST endpoints

This page shows how to turn a method of your API service into a WordPress REST route with two PHP attributes.

## Prerequisites

Your API service extends `WonderWp\Component\API\AbstractApiService` and is [registered in your manager](03_Registering_the_API_service.md).

## The two attributes

- `#[WPApiNamespace(namespace: '…')]`, on the class: the default namespace of every endpoint of the service.
- `#[WPApiEndpoint(url: '…', namespace: null, version: 'v1', args: [])]`, on a method: one route.

| Argument of `WPApiEndpoint` | Default | Role |
|---|---|---|
| `url` | required | Route, relative to the namespace. It can hold [path parameters](https://developer.wordpress.org/rest-api/extending-the-rest-api/routes-and-endpoints/), e.g. `/books/(?P<id>\d+)`. |
| `namespace` | `null` | Overrides the class namespace for this endpoint only. |
| `version` | `'v1'` | Appended to the namespace. |
| `args` | `[]` | The third argument of `register_rest_route()`: `methods`, `permission_callback`, `args`… |

The route is `/wp-json/<namespace>/<version><url>`. The method itself becomes the `callback`: it receives the `WP_REST_Request` and returns an array or a `WP_REST_Response`.

```php
<?php

namespace MyVendor\Plugin\Library\Service;

use WonderWp\Component\API\AbstractApiService;
use WonderWp\Component\API\Annotation\WPApiEndpoint;
use WonderWp\Component\API\Annotation\WPApiNamespace;

#[WPApiNamespace(namespace: 'library')]
class LibraryApiService extends AbstractApiService
{
    // DELETE /wp-json/library/v1/books/42
    #[WPApiEndpoint(
        url: '/books/(?P<id>\d+)',
        args: [
            'methods'             => 'DELETE',
            'permission_callback' => 'canDeleteBook',
            'args'                => ['id' => ['type' => 'integer', 'required' => true, 'validate_callback' => 'isBook']],
        ]
    )]
    public function deleteBook(\WP_REST_Request $request): \WP_REST_Response
    {
        wp_trash_post((int) $request->get_param('id'));

        return new \WP_REST_Response(null, 204);
    }

    // GET /wp-json/library-admin/v2/stats
    #[WPApiEndpoint(url: '/stats', namespace: 'library-admin', version: 'v2', args: ['permission_callback' => 'canManageLibrary'])]
    public function stats(): array
    {
        return ['books' => (int) wp_count_posts('book')->publish];
    }

    public function canDeleteBook(\WP_REST_Request $request): bool
    {
        return current_user_can('delete_post', (int) $request->get_param('id'));
    }

    public function canManageLibrary(): bool
    {
        return current_user_can('edit_others_posts');
    }

    public function isBook($value): bool
    {
        return get_post_type((int) $value) === 'book';
    }
}
```

Only PHP attributes are read. Doctrine docblock annotations (`@WPApiEndpoint(...)`) are ignored: see [Upgrading](99_Upgrading.md).

## Callbacks by name

An attribute cannot hold `$this` nor a closure. So, in `args` and in every nested array, the value of a key whose name contains `_callback` is resolved when the route is registered:

- if the service has a method with that name, the value becomes `[$service, 'name']`;
- otherwise it is passed to WordPress as is, as the name of a global function (`__return_true`, `absint`, `is_numeric`…).

Rules that follow from the code:

- give a string, never an array: `['permission_callback' => [Foo::class, 'check']]` is passed through to WordPress unresolved (the framework only rewrites a string that names a method of the service) — prefer a string method name so the framework binds `$this` for you;
- make these methods `public`: WordPress calls them from outside the class;
- they are **not** exposed as admin-ajax actions just because they're public: only a method carrying `#[WPAjaxEndpoint]` is (see [Declaring admin-ajax actions](02_Declaring_admin_ajax_actions.md)). A permission or validation callback stays unreachable from `admin-ajax.php` unless you deliberately add that attribute to it too.

## When registration happens

The attributes are read when your plugin manager runs. The routes themselves are registered on `rest_api_init`, which WordPress fires when it builds its REST server.
If an endpoint has no namespace (neither on the method nor on the class), the route is skipped with a `_doing_it_wrong()` warning instead of being registered — it does not take down the rest of the site's REST API. Check `/wp-json/` (and your `WP_DEBUG` log) after adding an endpoint.

## Security considerations

What the framework does for you, and what it does not:

- **Permission: denied by default.** Without an explicit `permission_callback` (or with an empty one), the framework does **not** register the route at all — it logs a `_doing_it_wrong()` warning and the endpoint answers 401/403 to everyone. Set `permission_callback` yourself: `'__return_true'` when the endpoint is really public, a method of the service otherwise. Check a capability (`current_user_can()`), not just `is_user_logged_in()`. WordPress's "list of endpoints" shape (`args` as a list of arg-arrays instead of one array) is rejected outright, with the same warning, rather than silently resolving to a public route.
- **Authentication comes from WordPress.** With cookie authentication (your own JavaScript), WordPress only recognises the user if the request carries a `wp_rest` nonce in the `X-WP-Nonce` header (`wp_create_nonce('wp_rest')`, or `wpApiSettings.nonce` with the `wp-api-fetch` script). Without it, the request runs as an anonymous visitor and your permission callback receives no user. The framework adds no other check.
- **Validate and sanitize every argument.** Declare each parameter in `args` with a `type`, `required`, and a `validate_callback` or `sanitize_callback` when the type is not enough. WordPress applies them before calling your method. In the method, read parameters with `$request->get_param()`, never from `$_GET` or `$_POST`.
- **Escape what you return** if a client renders it as HTML.

## See also

- [Declaring admin-ajax actions](02_Declaring_admin_ajax_actions.md) — the opt-in `#[WPAjaxEndpoint]` attribute
- [Registering the API service](03_Registering_the_API_service.md) — when the attributes are read
- [WordPress REST API handbook](https://developer.wordpress.org/rest-api/extending-the-rest-api/adding-custom-endpoints/) — arguments, schemas, permission callbacks
- [Reference](90_Reference.md) — attributes and public API
