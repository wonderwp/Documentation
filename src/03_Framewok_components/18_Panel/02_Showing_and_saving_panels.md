# Showing and saving panels

This page shows when to register your panels and hook their save, what the panel manager does on the edit screen and on save, and what it leaves to you.

## The panel manager

`Container::getInstance()['wwp.panel.Manager']` returns the `WonderWp\Component\Panel\PanelManager`. The container key is registered by the package and is shared: every plugin gets the same manager, which holds every registered panel.

The package hooks nothing by itself. You call two methods:

- `registerPanel(PostFieldPanelInterface $panel)` adds the meta box on each screen of the panel (when `add_meta_box()` is available, that is in the admin) and keeps the panel for the save;
- `savePanels($postId = 0, $post = null)` stores the posted values of the registered panels.

## Registering on the edit screen requests

```php
<?php

use MyVendor\Plugin\Library\Panel\BookDetailsPanel;
use WonderWp\Component\DependencyInjection\Container;

$registerPanels = function (): void {
    Container::getInstance()['wwp.panel.Manager']->registerPanel(new BookDetailsPanel());
};
add_action('load-post.php', $registerPanels);     // edit screen, and the save of the edit form
add_action('load-post-new.php', $registerPanels); // new post screen
```

The panel must be registered both when the edit screen is displayed and when its form is saved. `load-post.php` covers both: the edit form, classic or block editor, is posted to `post.php`.

Other hooks don't work as well:

- `add_meta_boxes` only fires when the screen is displayed: the panels are unknown when the form is saved, and nothing is stored;
- `admin_init` or `init` also register the panels during Quick Edit. Quick Edit posts the post type but none of the panel fields, so `savePanels()` **deletes every meta of the panels** of that post.

## Hooking the save

```php
<?php

use WonderWp\Component\DependencyInjection\Container;

add_action('save_post_book', function (int $postId, \WP_Post $post): void {
    Container::getInstance()['wwp.panel.Manager']->savePanels($postId, $post);
}, 10, 2);
```

`savePanels()` checks the capability and a per-panel nonce itself (see Security considerations below), so no guard is needed around the call. Passing the hook's own `$postId` and `$post` is preferred: it skips reading the request. The legacy call with no argument, `$manager->savePanels();`, still works unchanged — it then resolves the post id from `post_ID` in the request (the posted form, then the URL query string). Use the `save_post_<post_type>` hook of each post type that has panels, or `save_post`.

## What happens on the edit screen

WordPress calls `PanelManager::displayPanel()` for the box, which also prints a hidden nonce field for the panel (see Security considerations below). For each field of the panel, the manager looks for a value, in this order, and stops at the first non-empty one:

1. the post meta named after the field;
2. the key `<field name>` of the meta named after the panel id (see [Values grouped in one meta](03_Storing_values.md));
3. the same, with the panel id removed from the field name;
4. the value already set on the field object (its default).

The value goes through the panel's `formatFromDb()`, is set on the field, and the fields are rendered by the [form view](../05_Forms/04_Rendering_a_form.md), without `<form>` tag and without submit button.

## What happens on save

`savePanels($postId = 0, $post = null)`:

1. resolves the post id and the post, preferring the arguments; without them (the legacy call with no argument), falls back to `post_ID` in the request body, then the URL query string;
2. stops if there is no valid post, during an autosave (`DOING_AUTOSAVE`), or on a revision;
3. stops unless the current user can `edit_post` the resolved post — for every post type, not only pages;
4. for each registered panel whose screens contain the post type: verifies the panel's own nonce (see below), and skips the panel if it's missing or invalid;
5. for each named field of a verified panel: sanitizes the posted value for that field's type (see [Storing values](03_Storing_values.md)), rejects an array value unless the field accepts one, deletes the meta, then adds it back with the formatted value, if that value is not empty;
6. returns the post id.

## Current limits

- A field missing from the posted form loses its meta. A form that posts the post type and a valid nonce without every panel field (your own form, edited by hand or by other JS) erases the fields it omits.

## Security considerations

What the package checks, inside `savePanels()`: there is a valid, non-autosave, non-revision post; the current user can `edit_post` it; each panel's own nonce; values are sanitized per field type before they are stored; and only the panels of the resolved post type are saved.

- **The nonce.** `displayPanel()` prints a hidden field, scoped to the panel and the post id, each time the box is shown; `savePanels()` verifies it per panel. Only call `savePanels()` from a flow where the box was actually displayed: register the panels on `load-post.php` and `load-post-new.php` only, never on `init`, `admin_init` or from a front-end or AJAX request without emitting the same nonce yourself.
- **Per-field capability.** `edit_post` is the only capability checked. Whoever can edit the post can change every field of its panels — to hide a field from some roles, don't add it to the panel for them (see [Defining a panel](01_Defining_a_panel.md)).
- **Escaping.** The form view escapes nothing: saved values are printed as they are in the inputs. See [Rendering a form](../05_Forms/04_Rendering_a_form.md), and keep the panel metas protected (`_` prefix, see [Defining a panel](01_Defining_a_panel.md)).

## See also

- [Defining a panel](01_Defining_a_panel.md) — the panel and its fields
- [Storing values](03_Storing_values.md) — what is stored, and how it is read back
- [Reading request data](../04_Http_Foundation/01_Reading_request_data.md) — the `Request` object
- [save_post](https://developer.wordpress.org/reference/hooks/save_post/) — the WordPress hook
