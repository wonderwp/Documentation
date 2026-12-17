# Rendering an admin page

This page explains how a view renders an admin page from fragments, which view to pick, and which variables each fragment reads.

## Views and fragments

A view (`WonderWp\Component\Template\Views\AdminVue` and its subclasses) holds an ordered list of fragments. Each fragment (`WonderWp\Component\Template\Views\VueFrag`) is one PHP file. `render($params)` renders the fragments in order, and each one sees the keys of `$params` as variables: `'title' => …` becomes `$title`.

The package ships four views, ready in the container:

| Container key | Class | Fragments, in order |
|---|---|---|
| `wwp.views.baseAdmin` | `AdminVue` | header, tabs, content, footer |
| `wwp.views.listAdmin` | `ListAdminView` | header, tabs, list, footer |
| `wwp.views.editAdmin` | `EditAdminView` | header, tabs, edit, footer |
| `wwp.views.optionsAdmin` | `OptionsAdminView` | header, tabs, options, footer |

Every view is used in the same three steps:

```php
\WonderWp\Component\DependencyInjection\Container::getInstance()['wwp.views.baseAdmin']
    ->registerFrags($this->manager->getConfig('prefix'))   // 1. load the default fragments of the plugin
    ->render(['title' => get_admin_page_title(), 'tabs' => $this->getTabs(), 'content' => '…']); // 2-3. render
```

## Where the fragments come from

`registerFrags($prefix)` reads one container key per fragment, `<prefix>.wwp.path.templates.frags.<name>` (`header`, `tabs`, `content`, `list`, `edit`, `options`, `footer`). You don't define them: the manager of your plugin (`AbstractPluginManager::register()`, in `wonderwp/plugin-skeleton`) sets all seven when it registers, pointing at the `t_<name>.php` files shipped in `vendor/wonderwp/template/src/frags/`. The prefix is `sanitize_title()` of your plugin name, available as `$this->manager->getConfig('prefix')` in your controllers.

So the views work in the admin pages of a plugin built on `AbstractPluginManager`. Elsewhere the keys don't exist and `registerFrags()` throws a container exception, unless you pass your own fragments (see [Composing a page with your own fragments](05_Composing_a_page_with_your_own_fragments.md)).

## One view per page

Each `wwp.views.*` key gives you a **fresh view instance** every time you read it from the container. `registerFrags()` still **adds** fragments to whatever the view already holds, so don't call `registerFrags()` twice on the same instance — read the container key again instead, or build a new view directly: `(new \WonderWp\Component\Template\Views\AdminVue())->registerFrags($prefix)`.

## Variables read by the fragments

| Fragment | Variable | Expected value |
|---|---|---|
| `header` | `$title` | Required. Page title, escaped by the fragment. Opens `<div id="wonderwp-wrap">`. |
| `tabs` | `tabs` key of `render()` | `[index => ['libelle' => label, 'action' => action]]`, usually `$this->getTabs()`. Optional. |
| `content` | `$content` | HTML string, echoed as is. Optional. |
| `list` | `$listTableInstance`, `$notifications` | See [Listing items](02_Listing_items.md). |
| `edit` | `$formView`, `$formViewOpts`, `$notification` | See [Editing with a form](03_Editing_with_a_form.md). |
| `options` | `$options`, `$notification`, `$formAttributes` | See [Building an options page](04_Building_an_options_page.md). |
| `footer` | — | Closes the wrapper `<div>`. |

## Tabs

The tab bar renders one link per entry of `tabs`, to the current admin page with a `tab` parameter: `admin.php?page=<page>&tab=<index>`. The entry whose index equals the current `tab` (default `1`) gets the `nav-tab-active` class.
The admin controller turns that `tab` back into an action: `getRoute()` returns the `action` of the tab, and `route()` calls `<action>Action()`. See the [Admin controller](../../02_Creating_a_plugin/03_Plugin_architecture/05_Admin_controller.md) page.

`tabs` can come either from `render()`'s own `$params` or from the fragment's constructor (`new VueFrag($file, ['tabs' => …])`, as [Composing a page with your own fragments](05_Composing_a_page_with_your_own_fragments.md) does). The tab bar leaves the shared request untouched: code that reads `$request->query->get('tab')` after the page has rendered still sees it.

## Security considerations

The fragments mix escaped and raw output. What the package escapes, and what you escape yourself:

| Value | Escaped by the package? | What you do |
|---|---|---|
| `$title` | Yes, `esc_html()` | Pass plain text. Don't escape it yourself, or `&amp;` shows on screen. |
| Tab `libelle` | Yes, `esc_html()` | Pass plain text; don't escape it yourself either. |
| Tab index | Yes, `rawurlencode()` in the link | Any scalar works; prefer integers or slugs (`[a-z0-9_-]`) for a readable URL. |
| `$content` | **No**, echoed raw | Build it from escaped parts: `esc_html()` for text, `esc_url()` for links, `esc_attr()` for attributes, or `wp_kses_post()` for stored HTML. |

The page itself is protected by the capability given to `add_menu_page()` in your hook service. The header, tabs, content, list and edit fragments check no capability of their own; the options fragment does (nonce and capability before saving — see [Building an options page](04_Building_an_options_page.md)). Any other action that changes data must still check a nonce and a capability before rendering.

## See also

- [Listing items](02_Listing_items.md), [Editing with a form](03_Editing_with_a_form.md), [Building an options page](04_Building_an_options_page.md) — the other body fragments
- [Composing a page with your own fragments](05_Composing_a_page_with_your_own_fragments.md) — a page made of your own files
- [Reference](90_Reference.md) — container keys and public API
