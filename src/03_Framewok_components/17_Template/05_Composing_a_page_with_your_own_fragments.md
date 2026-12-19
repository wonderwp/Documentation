# Composing a page with your own fragments

This page shows how to build an admin page from your own fragment files, alone or mixed with the default ones.

## A fragment

A fragment is a `WonderWp\Component\Template\Views\VueFrag`: a PHP file, plus optional default variables.

```php
new \WonderWp\Component\Template\Views\VueFrag($templateFile, ['period' => 30]);
```

When it renders, the fragment merges its default variables with the variables given to `render()` (the `render()` ones win; nested arrays are merged key by key), turns each key into a variable, then `include`s the file. A fragment file is plain PHP and HTML:

```php
<?php
/** @var int $period */
/** @var array $loans */
?>
<p><?php printf(esc_html__('%1$d loans in the last %2$d days', 'library'), count($loans), $period); ?></p>
```

## Your own list of fragments

Pass the list as the second argument of `registerFrags()`: it replaces the default fragments of the view. The default files stay available under the container keys `<prefix>.wwp.path.templates.frags.<name>`:

```php
public function statsAction()
{
    $container = \WonderWp\Component\DependencyInjection\Container::getInstance();
    $prefix    = $this->manager->getConfig('prefix');
    $default   = fn (string $name) => new \WonderWp\Component\Template\Views\VueFrag($container["{$prefix}.wwp.path.templates.frags.{$name}"]);

    (new \WonderWp\Component\Template\Views\AdminVue())
        ->registerFrags($prefix, [
            $default('header'),
            $default('tabs'),
            new \WonderWp\Component\Template\Views\VueFrag(__DIR__ . '/../../admin/stats.php', ['period' => 30]),
            $default('footer'),
        ])
        ->render(['title' => get_admin_page_title(), 'tabs' => $this->getTabs(), 'loans' => []]);
}
```

Keep `header` first and `footer` last: the header opens `<div id="wonderwp-wrap">` and the footer closes it.
`addFrag($frag)` appends one more fragment to a view, after `registerFrags()`.

A new `AdminVue` is built here directly; reading `wwp.views.baseAdmin` from the container would work just as well, since each read already gives a fresh instance (see [Rendering an admin page](01_Rendering_an_admin_page.md)) — this example just has no use for the container's own default fragment registration.

## Variable names to avoid

The variables share the scope of `VueFrag::render()`, which already uses `this`, `values` and `params` for its own purpose. A key with one of these names is skipped rather than overwriting that variable or throwing, so it is safe to pass — but your fragment then can't read it as a plain variable under that name. Pick a different key if you need one.

## Security considerations

- **The file is included as PHP.** Build `$templateFile` from your own plugin paths (`__DIR__`, a manager config), never from request data or a stored value: that would let a visitor run another PHP file.
- **Every variable is yours to escape.** `VueFrag` passes values as they are. In your fragment, use `esc_html()` for text, `esc_attr()` for attributes, `esc_url()` for links, `wp_kses_post()` for stored HTML.
- **Don't pass request arrays whole** (`render($_GET)`): every key becomes a variable your fragment might not expect. Pick and sanitize the values you need.

## See also

- [Rendering an admin page](01_Rendering_an_admin_page.md) — the default views and their variables
- [Overriding the default fragments](06_Overriding_the_default_fragments.md) — rarely needed: replace a shipped fragment everywhere
- [Reference](90_Reference.md) — `VueFrag` and `AdminVue`
