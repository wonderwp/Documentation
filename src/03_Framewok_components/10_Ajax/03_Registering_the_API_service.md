# Registering the API service

This page explains how your API service is plugged into your plugin, and when its endpoints are registered.

## One line in your manager

API services are not discovered from a folder: you register yours once, under the reserved slot `ServiceInterface::API_SERVICE_NAME` (`api`), in your plugin manager's `register()` method:

```php
<?php

namespace MyVendor\Plugin\Library;

use MyVendor\Plugin\Library\Service\LibraryApiService;
use WonderWp\Component\DependencyInjection\Container;
use WonderWp\Component\PluginSkeleton\AbstractPluginManager;
use WonderWp\Component\Service\ServiceInterface;

class LibraryManager extends AbstractPluginManager
{
    public function register(Container $container)
    {
        parent::register($container);

        $this->addService(ServiceInterface::API_SERVICE_NAME, fn () => new LibraryApiService($this));

        return $this;
    }
}
```

There is nothing else to write: no hook, no call to `registerEndpoints()`.

Pass the manager to the constructor if your service needs it (`$this->manager->getConfig(…)`, `$this->manager->getService(…)`): the framework does not inject it.

## What the framework does

The package ships an `init.php` file, loaded with the other WonderWp bootstrap files. It hooks `wwp_register_api_service_towards_manager()` on `wwp.abstract_manager.run`, which every plugin manager fires from its `run()` method. For each manager, this function:

1. gets the service registered under `api`. If there is none, it does nothing;
2. if the service implements `WonderWp\Component\API\ApiServiceInterface`, calls its `registerEndpoints()`. Otherwise it ignores it silently;
3. `registerEndpoints()` reads the attributes, hooks the [REST routes](01_Declaring_REST_endpoints.md) on `rest_api_init` and the [admin-ajax actions](02_Declaring_admin_ajax_actions.md) on `wp_ajax_*`. It returns the list of method names it handled.

Because of step 1, the service is built on every request, as soon as the manager runs. Keep its constructor light.

## One API service per plugin

The `api` slot holds one service. Group the endpoints of a plugin in it, using the `namespace` argument of `#[WPApiEndpoint]` if some of them belong to another namespace. Each plugin has its own manager, so each plugin can have its own API service.

## When an endpoint does not show up

- The service is registered under the `api` slot and extends `AbstractApiService`.
- The method carries `#[WPApiEndpoint]`, the PHP attribute, not a `@WPApiEndpoint` docblock annotation.
- The class or the method has a namespace. Otherwise `/wp-json/` itself returns an error.
- Your REST route list: open `/wp-json/<namespace>/<version>` in a browser.
- For an admin-ajax action, the action name uses the short class name and the exact method name: `LibraryApiService.searchBooks`.

## See also

- [Declaring REST endpoints](01_Declaring_REST_endpoints.md)
- [Declaring admin-ajax actions](02_Declaring_admin_ajax_actions.md)
- [Plugin manager](../../02_Creating_a_plugin/03_Plugin_architecture/04_Plugin_Manager.md) — services, configs and `run()`
- [Reference](90_Reference.md) — the `api` slot and the hooks
