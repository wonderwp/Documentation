# Overriding the default fragments

This page shows how to replace the `t_*.php` files shipped with the package, for one plugin or for all of them.

## When do you need it?

Rarely. For one page of your own, pass your own fragments to the view instead: see [Composing a page with your own fragments](05_Composing_a_page_with_your_own_fragments.md). Replace a default fragment when every page that uses it must change, for example:

- your own options fragment, for a field type the shipped one doesn't support, or a different save/sanitize contract (see [Building an options page](04_Building_an_options_page.md));
- a different header or tab bar on every admin page of your plugins.

## How the fragment paths are resolved

1. The framework loader sets `wwp.path.templates.frags` to the folder of the shipped files, `<project root>/vendor/wonderwp/template/src/frags/`.
2. When a plugin manager registers (in its constructor, through `AbstractPluginManager::register()`), it sets one key per fragment: `<prefix>.wwp.path.templates.frags.<name>` = `<wwp.path.templates.frags>/t_<name>.php`, for `header`, `list`, `edit`, `tabs`, `options`, `content` and `footer`.
3. `registerFrags($prefix)` reads these keys each time a page is rendered.

You can change the value at step 1 (all plugins) or at step 2 (one plugin, one fragment).

## One fragment, one plugin

In your plugin manager, after `parent::register()`, point the key at your file:

```php
public function register(\WonderWp\Component\DependencyInjection\Container $container)
{
    parent::register($container);

    $prefix = $this->getConfig('prefix');
    $container["{$prefix}.wwp.path.templates.frags.options"] = __DIR__ . '/../admin/t_options.php';

    // controllers, services, configs…
}
```

Every view of this plugin now renders your file in place of the shipped `t_options.php`. Your fragment receives the same variables (see [Rendering an admin page](01_Rendering_an_admin_page.md)).

## Every fragment, every plugin

Set `wwp.path.templates.frags` to a folder of yours **before** the plugin managers register. That folder must hold all seven files, `t_header.php` to `t_footer.php`: copy the shipped ones and change what you need.

The framework loader sets the default then fires `wonderwp.loader.load` with the container. Code loaded before the loader (a package `init.php`, an earlier must-use plugin) can change it there:

```php
add_action('wonderwp.loader.load', function (\WonderWp\Component\DependencyInjection\Container $container) {
    $container['wwp.path.templates.frags'] = WPMU_PLUGIN_DIR . '/my-admin-frags';
});
```

Code that runs after the loader but before the plugins (a must-use plugin) can set `Container::getInstance()['wwp.path.templates.frags']` directly.

## Replacing a view

The views themselves are container keys too (`wwp.views.baseAdmin`, `wwp.views.listAdmin`, `wwp.views.editAdmin`, `wwp.views.optionsAdmin`), each a Pimple `factory()`: a fresh instance on every read (see [Rendering an admin page](01_Rendering_an_admin_page.md)). To change the list of fragments of a view everywhere, set the key to `$container->factory(fn () => new YourAdminVueSubclass())`, with its own `registerFrags()` — keep it a factory, or every read of the key starts sharing the same instance again. Set it on `wonderwp.loader.load` at a priority above 10, after the package has set its own.

## Security considerations

- Your fragment replaces the package's: it must escape what it prints (`esc_html()`, `esc_attr()`, `esc_url()`), and an options fragment must check a nonce and the capability before saving.
- Paths are included as PHP: build them from your own code (`__DIR__`, `WPMU_PLUGIN_DIR`), never from request data or stored values.

## See also

- [Composing a page with your own fragments](05_Composing_a_page_with_your_own_fragments.md) — your own fragments for a single page
- [Reference](90_Reference.md) — the container keys
