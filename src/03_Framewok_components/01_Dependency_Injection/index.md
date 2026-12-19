# Dependency Injection

The `wonderwp/dependency-injection` package provides the container of the framework: one [Pimple](https://github.com/silexphp/Pimple) container, shared by the whole site, that holds the default components (mailer, router, form, cache…).
It is built and filled for you before your plugins load: you read the keys you need and pass them to your services. There is nothing to create and nothing to register.

## When to use it

- A service of your plugin needs a framework component (the mailer, the HTTP requester, a form…): read its key in your manager and inject it.
- You want to swap a component for the whole site, a mailer that goes through an API for example, without touching the services that use it.
- To register the controllers and services of your own plugin, use the manager of [wonderwp/plugin-skeleton](../../02_Creating_a_plugin/03_Plugin_architecture/04_Plugin_Manager.md), not the container.

## Quick start

`composer require wonderwp/dependency-injection` (PHP ^8.3, WordPress 7). It is already installed with `wonderwp/wonderwp`.

In your plugin manager, give your service the component it needs:

```php
<?php

namespace MyVendor\Plugin\Contact;

use MyVendor\Plugin\Contact\Service\ContactNotifier;
use WonderWp\Component\DependencyInjection\Container;
use WonderWp\Component\PluginSkeleton\AbstractPluginManager;

class ContactManager extends AbstractPluginManager
{
    public function register(Container $container)
    {
        parent::register($container);

        $this->addService('contactNotifier', fn () => new ContactNotifier($container['wwp.mailing.mailer']));

        return $this;
    }
}
```

That's all. `ContactNotifier` receives a `MailerInterface` in its constructor and never sees the container. The key is read the first time the service is used, so it gets whichever mailer is defined at that moment.

## Key concepts

- **The container** — a single Pimple container, filled by each package's `init.php` while WordPress loads the must-use plugins, then handed to every manager. → [Reading from the container](01_Reading_from_the_container.md)
- **Keys** — each component is stored under a key such as `wwp.mailing.mailer`. Each package lists its keys on its own Reference page. → [Reading from the container](01_Reading_from_the_container.md)
- **Parameters, shared services, factories** — a key holds a value, an object built once, or an object built again at each read. → [Defining entries](02_Defining_entries.md)
- **Injection rather than lookup** — read the key in the manager and pass the object to your service, instead of calling `Container::getInstance()` everywhere. → [Reading from the container](01_Reading_from_the_container.md)

## Configuration

No configuration.

Full list of container keys, manager service slots and hooks: [Reference](90_Reference.md)

## Going further

- [Reading from the container](01_Reading_from_the_container.md) — getting the container, reading a key, finding the keys of each package
- [Defining entries](02_Defining_entries.md) — parameters, shared services and factories, naming your own keys
- [Overriding a container key](03_Overriding_a_container_key.md) — rarely needed: replace a default component for the whole site, decorate it, or swap the container in a test
- [Reference](90_Reference.md) — container keys, service slots, hooks, public API
- [Upgrading](99_Upgrading.md) — `Container::dump()` removed, stricter `setInstance()`

## See also

- [Plugin Manager](../../02_Creating_a_plugin/03_Plugin_architecture/04_Plugin_Manager.md) — where your controllers and services are registered, and where the container is handed to you
- [Mailing](../09_Mailing/index.md), [HTTP requester](../13_Requester/index.md), [Forms](../05_Forms/index.md), [Routing](../03_Routing/index.md) — components you read from the container
- [Pimple documentation](https://github.com/silexphp/Pimple) — the library behind the container
