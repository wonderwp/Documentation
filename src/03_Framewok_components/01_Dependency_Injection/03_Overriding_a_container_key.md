# Overriding a container key

This page shows how to replace or decorate a default component of the framework for the whole site, by redefining its container key, and how to swap the container in a unit test.

## When do you need this?

Rarely. Most sites use the default components as they are, and set them up with the options and filters described on each package's page. Redefine a key when:

- the whole site must use another implementation: a mailer that goes through an API, a requester built on another HTTP client;
- you want to add behaviour around a default component (logging, a cache) without rewriting it;
- a test must run without the real component.

To give **one** service another component, don't touch the container: pass the other object to that service in your manager.

## Replacing a key

Assign the key again, with the same kind of entry as the original: keep a factory a factory, so that each read still returns a fresh object. The kind of each key is given on its package's Reference page.

```php
// In your plugin manager's register(Container $container) method:
$container['wwp.mailing.mailer'] = $container->factory(
    fn () => new \WonderWp\Component\Mailing\Gateways\MandrillMailer(MANDRILL_API_KEY)
);
```

This is a global change: every service that reads the key after this point gets the new object, including the services of other plugins. Your replacement must implement the same interface as the default (`MailerInterface` here).

Define the override in **one** place only. If two plugins redefine the same key, the one that loads last wins.

## When the override is taken into account

Pimple accepts a new definition as long as nobody has read the key as a shared service:

| Kind of the key | Already read? | Redefining it |
|---|---|---|
| Parameter or factory | yes or no | Works. Objects built before keep the old value. |
| Shared service | no | Works. |
| Shared service | yes | Throws `Pimple\Exception\FrozenServiceException`. |

So define your override as early as possible: in your plugin manager's `register()` method, or in your plugin's bootstrap file before the manager is built. A few framework services are read as soon as the **first** plugin manager runs, so they are frozen before any plugin's own code gets a chance to override them: `wwp.hook.manager`, `wwp.service.servicesAutoloader` and `wwp.cache.file`. When another manager runs before yours (the generator must-use plugin, or a plugin loaded earlier), your plugin can no longer replace them — `register()` is too late.

The only point where **all** keys, these three included, are still redefinable is the `wonderwp.loader.load` action itself, with a priority higher than 10 (the framework's own listeners run at the default priority). It fires while WordPress loads the must-use plugins, before any regular plugin's code runs — so you can only hook into it from a mu-plugin that loads before `wonderwp-mu-proxy.php` (WordPress loads `mu-plugins/` alphabetically), for example `mu-plugins/00-wwp-container.php`:

```php
<?php
// mu-plugins/00-wwp-container.php
add_action('wonderwp.loader.load', function (\WonderWp\Component\DependencyInjection\Container $container) {
    $container['wwp.hook.manager'] = new \MyVendor\Logging\LoggingHookManager();
}, 20);
```

Reserve this for an override that must win over every plugin, such as a security hardening of `wwp.hook.manager`, `wwp.service.servicesAutoloader` or `wwp.cache.file`. Anything else belongs in your plugin manager's `register()`.

## Decorating a key

To keep the default component and add behaviour around it, use `extend()`. The closure receives the object built by the original definition and the container:

```php
// In your plugin manager's register(Container $container) method:
$container->extend('wwp.http.requester', function ($requester, $c) {
    return new \MyVendor\Http\LoggingRequester($requester);
});
```

`extend()` keeps the kind of the key (a factory stays a factory). Like a redefinition, it throws `FrozenServiceException` once the service has been read, and `UnknownIdentifierException` when the key does not exist yet.

## Swapping the container in a unit test

Classes that call `Container::getInstance()` can be tested with a container of your own. `setInstance()` replaces the instance that `getInstance()` returns:

```php
use WonderWp\Component\DependencyInjection\Container;

$container = new Container();
$container['wwp.mailing.mailer'] = $container->factory(fn () => new \WonderWp\Component\Mailing\Gateways\FakeMailer());
Container::setInstance($container);
```

The instance is static: it stays in place for the following tests. Keep a reference to the previous one and restore it in `tearDown()`. For a class that receives its dependencies in its constructor, you don't need any of this: pass it the fake directly.

## See also

- [Reading from the container](01_Reading_from_the_container.md) — how services get their components
- [Defining entries](02_Defining_entries.md) — parameters, shared services, factories
- [Overriding the mailer](../09_Mailing/03_Overriding_the_mailer.md) and [Overriding the requester](../13_Requester/03_Overriding_the_requester.md) — the two components most often replaced
