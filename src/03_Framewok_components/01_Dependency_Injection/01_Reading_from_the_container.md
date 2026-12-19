# Reading from the container

This page shows where the container comes from, how to get it in your code, and how to read a key.

## Where the container comes from

You never create the container. While WordPress loads the must-use plugins, the framework:

1. includes the `init.php` file of each installed `wonderwp/*` package;
2. builds the container with `Container::getInstance()` and stores a few paths in it (`path_root`, `path_framework_root`…);
3. fires the `wonderwp.loader.load` action with the container: each package's `init.php` adds its default keys there (`wwp.mailing.mailer`, `wwp.http.requester`, `wwp.form.form`…).

When your plugin starts, every default key already exists. Each plugin manager that extends `AbstractPluginManager` also stores itself in the container, under `<plugin-prefix>.Manager`.

## Getting the container

Use the first one that applies:

| Where you are | How you get it |
|---|---|
| Your plugin manager | The `$container` argument of `register(Container $container)`, or `$this->container` |
| A service that extends `WonderWp\Component\Service\AbstractContainerAwareService` | `$this->getContainer()` |
| Anywhere else | `\WonderWp\Component\DependencyInjection\Container::getInstance()` |

Any class can receive the container with `WonderWp\Component\DependencyInjection\ContainerAwareTrait`, which adds `setContainer()` and `getContainer()`; declare `ContainerAwareInterface` with it.

## Reading a key

The container works like an array:

```php
$mailer = $container['wwp.mailing.mailer'];

if (isset($container['wwp.search.engine'])) {
    $engine = $container['wwp.search.engine'];
}
```

`offsetGet()` and `offsetExists()` do the same as `[]` and `isset()`. Reading a key that does not exist throws `Pimple\Exception\UnknownIdentifierException`: test it first when the package that defines it may be missing.

What you get depends on how the key was defined (see [Defining entries](02_Defining_entries.md)):

- a **parameter** gives its value (a path, a class name, an array);
- a **shared service** gives the same object at every read, built at the first one;
- a **factory** gives a new object at every read. This is the case of `wwp.mailing.mailer` and of the form keys, so two services never share a half-filled email or form.

## Injecting rather than looking up

Read the keys in your manager and pass the objects to your services:

```php
// In your plugin manager's register(Container $container) method:
$this->addService('bookCatalog', fn () => new BookCatalogClient($container['wwp.http.requester']));
```

Your service then depends on an interface (`RequesterInterface`), not on the container: you can test it with a fake, and it does not need to know any key. Calling `Container::getInstance()` from inside your classes works too, but it hides their dependencies (the "service locator" pattern): keep it for the places that have no other way in, such as a WordPress callback or a template.

Wrap the read in the service closure, as above, rather than reading the key at the top of `register()`: the key is then read when the service is first used, and you get the component that is defined at that time.

## Finding the keys

Each package lists the keys it defines on its own Reference page, for example:

- [Mailing](../09_Mailing/90_Reference.md): `wwp.mailing.mailer`
- [HTTP requester](../13_Requester/90_Reference.md): `wwp.http.requester`
- [Forms](../05_Forms/90_Reference.md), [Routing](../03_Routing/90_Reference.md), [Assets](../02_Assets/90_Reference.md), [Template](../17_Template/90_Reference.md), [Sanitizer](../14_Sanitizer/90_Reference.md), [Custom Post Types](../15_Custom_Post_Types/90_Reference.md)

To see what is defined on a given site, list the keys at run time:

```php
$keys = \WonderWp\Component\DependencyInjection\Container::getInstance()->keys();
```

## See also

- [Defining entries](02_Defining_entries.md) — parameters, shared services, factories
- [Plugin Manager](../../02_Creating_a_plugin/03_Plugin_architecture/04_Plugin_Manager.md) — `register()`, `addService()`
- [Reference](90_Reference.md) — `Container`, `ContainerAwareTrait`, `ContainerAwareInterface`
