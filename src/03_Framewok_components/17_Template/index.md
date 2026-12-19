# Template

The `wonderwp/template` package renders the admin pages of a WonderWp plugin from small PHP fragments: a header, a tab bar, a body (content, list table, form or options) and a footer.
The views are in the container and every plugin manager already knows where the fragments are: there is no view to register and no template path to declare.

## When to use it

- Your plugin has an admin page, opened from its admin controller, and you want the standard WonderWp layout: title, tabs, body.
- You list your items with a WordPress list table, or edit one with a [form](../05_Forms/index.md).
- You need a quick settings page made of a few WordPress options.
- For a front-end template, use your theme or your public controller instead: the fragments use admin markup, and the list fragment calls admin-only functions.

## Quick start

`composer require wonderwp/template` (PHP ^8.3, WordPress 7)

In the admin controller of your plugin, `includes/Controller/LibraryAdminController.php`:

```php
<?php

namespace MyVendor\Plugin\Library\Controller;

use WonderWp\Component\DependencyInjection\Container;
use WonderWp\Component\PluginSkeleton\Controller\AbstractPluginBackendController;

class LibraryAdminController extends AbstractPluginBackendController
{
    public function defaultAction()
    {
        Container::getInstance()['wwp.views.baseAdmin']
            ->registerFrags($this->manager->getConfig('prefix'))
            ->render([
                'title'   => get_admin_page_title(),
                'tabs'    => $this->getTabs(),
                'content' => '<p>' . esc_html__('Welcome to the library.', 'library') . '</p>',
            ]);
    }
}
```

That's all. The page shows the escaped title, the tabs of `getTabs()` and your content, wrapped in `<div id="wonderwp-wrap">`.
The `listAction()` your controller inherits already renders the list view the same way.

## Key concepts

- **View** — an object holding an ordered list of fragments; four ready-made views live under `wwp.views.*`. → [Rendering an admin page](01_Rendering_an_admin_page.md)
- **Fragment** — a PHP file rendered with the variables you pass to `render()`. → [Rendering an admin page](01_Rendering_an_admin_page.md)
- **List and edit pages** — a WordPress list table, or a form from `wonderwp/form`, between the header and the footer. → [Listing items](02_Listing_items.md), [Editing with a form](03_Editing_with_a_form.md)
- **Options page** — an array of option definitions, rendered as a form that saves them with `update_option()`. → [Building an options page](04_Building_an_options_page.md)
- **Your own fragments** — pass your own list of fragments to a view for a page of your own. → [Composing a page with your own fragments](05_Composing_a_page_with_your_own_fragments.md)

## Configuration

No configuration of its own. What a page shows is set by the variables you pass to `render()`, including the options page's `optionsCapability` and `submitLabel` → [Rendering an admin page](01_Rendering_an_admin_page.md), [Building an options page](04_Building_an_options_page.md)

Full list of container keys, manager service slots and hooks: [Reference](90_Reference.md)

## Going further

- [Rendering an admin page](01_Rendering_an_admin_page.md) — views, fragments, tabs, the variables each fragment reads
- [Listing items](02_Listing_items.md) — the list view and its list table
- [Editing with a form](03_Editing_with_a_form.md) — the edit view and a `wonderwp/form` form view
- [Building an options page](04_Building_an_options_page.md) — option definitions, saving, sanitizing
- [Composing a page with your own fragments](05_Composing_a_page_with_your_own_fragments.md) — `VueFrag` and custom fragment lists
- [Overriding the default fragments](06_Overriding_the_default_fragments.md) — rarely needed: replace the shipped `t_*.php` files for one plugin or for all
- [Reference](90_Reference.md) — container keys, service slots, hooks, public API
- [Upgrading](99_Upgrading.md) — options-page capability, password fields, submit button label

## See also

- [Admin controller](../../02_Creating_a_plugin/03_Plugin_architecture/05_Admin_controller.md) — the controller that calls these views, its tabs and actions
- [Forms](../05_Forms/index.md) — the form view rendered by the edit page
- [Http Foundation](../04_Http_Foundation/index.md) — the request read by the tab bar and the options page
