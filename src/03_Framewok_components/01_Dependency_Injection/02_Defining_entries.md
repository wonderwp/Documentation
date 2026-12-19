# Defining entries

This page explains the three kinds of container entries, so that you know what a key gives you, and how to add a key of your own when several plugins must share something.

Most plugins never add a key: their services belong in their manager (`addService()`), and the framework keys already exist.

## The three kinds of entries

The container is a [Pimple](https://github.com/silexphp/Pimple) container. A key is defined by assigning it:

```php
use WonderWp\Component\DependencyInjection\Container;

// Parameter: anything that is not a closure is stored and returned as is.
$container['myvendor.library.isbn_endpoint'] = 'https://example.com/api/books';

// Shared service: the closure runs at the first read; every read then returns that same object.
$container['myvendor.library.catalog'] = function (Container $c) {
    return new \MyVendor\Plugin\Library\Service\BookCatalogClient($c['wwp.http.requester']);
};

// Factory: the closure runs at every read and returns a new object each time.
$container['myvendor.library.report'] = $container->factory(fn () => new \MyVendor\Plugin\Library\Report());

// A closure stored as a value, not run: wrap it with protect().
$container['myvendor.library.slugger'] = $container->protect(fn (string $title) => sanitize_title($title));
```

The closure receives the container: read the other keys from it (`$c['wwp.http.requester']`) rather than from a variable captured earlier.

Choose the kind from how the object is used:

- **Shared service** for an object without per-use state: a requester, a router, a catalog client.
- **Factory** for an object you fill and then use once: an email, a form, a report.
- **Parameter** for a value: a path, a URL, a class name.

To get the closure behind a service instead of the object it builds, use `$container->raw('myvendor.library.catalog')`.

## Naming your keys

The framework keys start with `wwp.` and plugin managers use `<plugin-prefix>.Manager`. Prefix yours with your vendor or plugin name (`myvendor.library.catalog`): the container is shared by the whole site, and a key defined twice silently replaces the first one (or throws, if the first one was a shared service already read).

## Where to define them

In your plugin manager's `register(Container $container)` method, after `parent::register($container)`. Your plugin's keys then exist as soon as its manager is built, before any hook of the page runs.

A key that another plugin must read exists only once your plugin has loaded: the other plugin should read it in a closure or a hook, not while its own file is included, and test it with `isset()`.

## See also

- [Reading from the container](01_Reading_from_the_container.md) — getting the container and reading a key
- [Overriding a container key](03_Overriding_a_container_key.md) — rarely needed: redefine a framework key
- [Pimple documentation](https://github.com/silexphp/Pimple) — `factory()`, `protect()`, `raw()`, `extend()`, service providers
