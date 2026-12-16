# API

The `wonderwp/api` package turns the methods of one service class into WordPress REST endpoints and admin-ajax actions.
Put a PHP attribute on a method and it becomes a REST route: there is no `register_rest_route()` call and no `rest_api_init` hook to write.

## When to use it

- Your plugin exposes JSON endpoints to its own JavaScript, a mobile app or another site, through the WordPress REST API.
- You maintain front-end code that still posts to `admin-ajax.php`.
- To call a remote API from PHP, use the [requester of wonderwp/http](../13_Requester/index.md).

## Quick start

`composer require wonderwp/api` (PHP ^8.3, WordPress 7)

Create `includes/Service/LibraryApiService.php` in your plugin:

```php
<?php

namespace MyVendor\Plugin\Library\Service;

use WonderWp\Component\API\AbstractApiService;
use WonderWp\Component\API\Annotation\WPApiEndpoint;
use WonderWp\Component\API\Annotation\WPApiNamespace;

#[WPApiNamespace(namespace: 'library')]
class LibraryApiService extends AbstractApiService
{
    #[WPApiEndpoint(url: '/books', args: ['methods' => 'GET', 'permission_callback' => '__return_true'])]
    public function listBooks(\WP_REST_Request $request): array
    {
        return ['books' => wp_list_pluck(get_posts(['post_type' => 'book']), 'post_title')];
    }
}
```

Then register it once, in your plugin manager's `register()` method:
`$this->addService(ServiceInterface::API_SERVICE_NAME, fn () => new LibraryApiService($this));`

That's all. When your plugin manager runs, the framework reads the attributes and, on `rest_api_init`, registers `GET /wp-json/library/v1/books`.

## Key concepts

- **API service** — one class per plugin, extending `AbstractApiService`, registered under the `api` slot of your manager. → [Registering the API service](03_Registering_the_API_service.md)
- **REST endpoint** — a method carrying `#[WPApiEndpoint]`, under the namespace given by `#[WPApiNamespace]`. → [Declaring REST endpoints](01_Declaring_REST_endpoints.md)
- **Callbacks by name** — `permission_callback`, `validate_callback` and `sanitize_callback` can name a method of the service. → [Declaring REST endpoints](01_Declaring_REST_endpoints.md)
- **Admin-ajax action** — a method carrying `#[WPAjaxEndpoint]` is callable as `ClassName.method` through `admin-ajax.php`, closed to logged-in users with a valid nonce by default. A method with neither attribute is not exposed anywhere. → [Declaring admin-ajax actions](02_Declaring_admin_ajax_actions.md)

## Configuration

No configuration. Namespaces, versions and route arguments are set in the attributes. → [Declaring REST endpoints](01_Declaring_REST_endpoints.md)

Full list of container keys, manager service slots and hooks: [Reference](90_Reference.md)

## Going further

- [Declaring REST endpoints](01_Declaring_REST_endpoints.md) — attributes, URLs, arguments, callbacks, permissions
- [Declaring admin-ajax actions](02_Declaring_admin_ajax_actions.md) — action names, reading the request, answering with a `Result`
- [Registering the API service](03_Registering_the_API_service.md) — the manager slot, when endpoints are registered
- [Overriding endpoint registration](04_Overriding_endpoint_registration.md) — rarely needed: choose which methods become endpoints, or register a second service by hand
- [Reference](90_Reference.md) — container keys, service slots, hooks, public API
- [Upgrading](99_Upgrading.md) — from Doctrine annotations to PHP attributes

## See also

- [Http Foundation](../04_Http_Foundation/index.md) — the `Request` and `Result` objects used by admin-ajax actions
- [Services](../../02_Creating_a_plugin/04_Services/index.md) and [Plugin manager](../../02_Creating_a_plugin/03_Plugin_architecture/04_Plugin_Manager.md) — how services plug into a plugin
- [WordPress REST API handbook](https://developer.wordpress.org/rest-api/extending-the-rest-api/adding-custom-endpoints/) — the arguments accepted by `register_rest_route()`
