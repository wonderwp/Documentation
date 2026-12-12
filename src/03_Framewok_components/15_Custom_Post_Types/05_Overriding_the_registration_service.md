# Overriding the registration service

This page shows how to replace the default registration service, or register definitions by hand. Most plugins never need it: [automatic discovery](02_Automatic_discovery.md) registers your definitions on its own.

## When to override

Override the service only to add behaviour around registration, for example:

- logging the post types WordPress refused;
- registering admin columns or post metas next to your post types (for metas, [wonderwp/custom-fields](https://github.com/wonderwp/CustomFields) or a hook on `init` are usually simpler);
- changing how definitions are discovered.

To change the discovery folder, you don't need your own service: set the [manager config keys](02_Automatic_discovery.md) instead.

## Extending the default service

Extend `WonderWp\Component\CPT\Service\CustomPostTypeService` and keep the parent behaviour:

```php
<?php

namespace MyVendor\Plugin\Library\Service;

use WonderWp\Component\CPT\Service\CustomPostTypeService;

class LibraryPostTypeService extends CustomPostTypeService
{
    public function register()
    {
        parent::register(); // keeps the automatic discovery
        // Your own hooks (admin columns, ...).
    }
}
```

Then register it in your manager under the reserved name `ServiceInterface::CUSTOM_POST_TYPE_SERVICE_NAME` (`custom_post_type`). The framework then calls its `register()` method instead of creating the default service:

```php
// In your plugin manager's register() method:
$this->addService(ServiceInterface::CUSTOM_POST_TYPE_SERVICE_NAME, function () {
    return new LibraryPostTypeService($this);
});
```

Pass the manager to the constructor: the framework does not inject it into your service, and discovery needs it to read `path.root`.

To change the discovery itself, override `resolveDiscoveryPaths(array $discoveryPaths): array` or `afterAutoload(...)`, from the `WonderWp\Component\CPT\Traits\HasCustomPostTypeAutoloader` trait.

## Registration responses

`registerCustomPostTypes()` returns an array of `WonderWp\Component\CPT\Response\CustomPostTypeRegistrationResponse`, indexed by post type key. `registerCustomPostType()` returns a single one. A response gives you:

- `isSuccess()`: `true` on success (code 200);
- `getMsgKey()`: `CustomPostTypeRegistrationResponseInterface::SUCCESS` (`cpt.registration.success`) or `::ERROR` (`cpt.registration.error`);
- `getWpRegistrationResult()`: the `WP_Post_Type` created by WordPress, on success;
- `getError()`: on failure, a `WonderWp\Component\CPT\Exception\CustomPostTypeRegistrationException` carrying the message of the `WP_Error` returned by `register_post_type()`, or any other exception raised during registration. `getCode()` then returns 500 for the errors of WordPress itself.

Registration never throws: errors are always returned in the response. To log failures, override `registerCustomPostTypes()` in your service, call the parent and inspect what it returns.

## Registering definitions by hand

Outside of a plugin manager, in a test or a one-off script for instance, you can feed a service yourself, from a hook on `init`:

```php
<?php

use MyVendor\Plugin\Library\PostTypes\BookPostType;
use WonderWp\Component\CPT\Service\CustomPostTypeService;

add_action('init', function () {
    $service = new CustomPostTypeService();
    $service->addCustomPostType(new BookPostType());

    foreach ($service->registerCustomPostTypes() as $key => $response) {
        if (!$response->isSuccess()) {
            error_log(sprintf('CPT %s not registered: %s', $key, $response->getError()?->getMessage()));
        }
    }
});
```

Don't call `register()` on such a service: without a manager, discovery can't run. Inside a plugin, rely on the automatic discovery.

## Security considerations

- If you override `resolveDiscoveryPaths()`, build the paths from your manager config only: every PHP file under them is included on every request.
- Don't log request data with registration errors.

## See also

- [Automatic discovery](02_Automatic_discovery.md) — the default behaviour you are overriding
- [Services](../../02_Creating_a_plugin/04_Services/index.md) — how services plug into a plugin manager
- [Reference](90_Reference.md) — public API of the service, responses and exceptions
