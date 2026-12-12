# Panel

The `wonderwp/panel` package adds meta boxes made of [form](../05_Forms/index.md) fields to the post edit screen, and saves each field as a post meta.
You declare the panel and its fields; the shared panel manager renders the fields with the saved values and stores what is posted. Panels are not discovered: you register them and hook the save yourself.

## When to use it

- You add a few editable fields (ISBN, subtitle, external link…) to the edit screen of a post type, in the classic editor or below the block editor.
- You want those fields built with the same field classes as your other WonderWp forms.
- To declare metas for the REST API or for blocks, use [wonderwp/custom-fields](https://github.com/wonderwp/CustomFields) or `register_post_meta()` instead.
- To declare the post type itself, see [Custom Post Types](../15_Custom_Post_Types/index.md).

## Quick start

`composer require wonderwp/panel` (PHP ^8.3, WordPress 7)

In your plugin bootstrap file (or the `register()` method of your hook service):

```php
<?php

use WonderWp\Component\DependencyInjection\Container;
use WonderWp\Component\Form\Field\InputField;
use WonderWp\Component\Panel\PostFieldPanel\PostFieldPanel;

$registerBookPanel = function (): void {
    $panel = new PostFieldPanel('book_details', __('Book details', 'my-plugin'), null, ['book']);
    $panel->setFields([new InputField('_book_isbn', null, ['label' => __('ISBN', 'my-plugin')])]);
    Container::getInstance()['wwp.panel.Manager']->registerPanel($panel);
};
add_action('load-post.php', $registerBookPanel);
add_action('load-post-new.php', $registerBookPanel);

add_action('save_post_book', function (int $postId, \WP_Post $post): void {
    Container::getInstance()['wwp.panel.Manager']->savePanels($postId, $post);
}, 10, 2);
```

A "Book details" box now shows on the edit screen of books, with an ISBN field filled from the `_book_isbn` meta. When the post is updated, the posted ISBN is sanitized and stored back in `_book_isbn`.
`savePanels()` checks the capability and a per-panel nonce itself: see [Showing and saving panels](02_Showing_and_saving_panels.md).

## Key concepts

- **Panel** — a meta box definition: an id, a title, the post types it shows on, and a list of form fields. → [Defining a panel](01_Defining_a_panel.md)
- **Panel manager** — one shared object (`wwp.panel.Manager`) that adds the meta boxes, renders them and saves them. → [Showing and saving panels](02_Showing_and_saving_panels.md)
- **One meta per field** — each field is stored under its own name as meta key; arrays are stored as JSON. → [Storing values](03_Storing_values.md)

## Configuration

No configuration. What a panel shows and stores is set in its definition. → [Defining a panel](01_Defining_a_panel.md)

This package deliberately has no auto-discovery or auto-registration hook for panels — you call `registerPanel()` yourself, as shown above. Projects that want panels to register themselves from a convention (a directory of classes, a tag) build that on top, as [wonderwp-plugin-core](https://github.com/wonderwp/wonderwp-plugin-core) already does for its own panels; it isn't part of this package.

Full list of container keys, manager service slots and hooks: [Reference](90_Reference.md)

## Going further

- [Defining a panel](01_Defining_a_panel.md) — id, title, post types, fields, what is ignored
- [Showing and saving panels](02_Showing_and_saving_panels.md) — which hooks to use, what the manager checks, what it still leaves to you
- [Storing values](03_Storing_values.md) — meta keys, sanitization, JSON, values grouped in one meta
- [Reference](90_Reference.md) — container keys, hooks, public API
- [Upgrading](99_Upgrading.md) — new meta keys, JSON storage, static format methods, the deprecated `Panel` and `PanelInterface`

## See also

- [Forms](../05_Forms/index.md) — the fields a panel is made of, and how they are rendered
- [Sanitizer](../14_Sanitizer/index.md) — what happens to posted values before they are stored
- [Dependency Injection](../01_Dependency_Injection/index.md) — the container that holds the panel manager
- [add_meta_box()](https://developer.wordpress.org/reference/functions/add_meta_box/) — the WordPress function behind each panel
