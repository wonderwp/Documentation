# Custom Post Types

The `wonderwp/customposttype` package lets you declare WordPress custom post types as small definition classes.
Drop a definition in your plugin: it is discovered and registered automatically. There is no service to write and nothing to wire in your manager.

## When to use it

- You add a content type (books, events, case studies…) to a WonderWp plugin or theme.
- You want the posts of that type to be reachable under several URL bases, one per language for example.
- To declare a taxonomy, use [wonderwp/taxonomy](https://github.com/wonderwp/Taxonomy). To declare post metas, use [wonderwp/custom-fields](https://github.com/wonderwp/CustomFields) or `register_post_meta()` — neither exposes a meta in REST on its own; you decide that with `show_in_rest` and `auth_callback` (see [Defining a post type](01_Defining_a_post_type.md#security-considerations)).
- To fetch the posts, use a [repository](../04_Repository/index.md).

## Quick start

`composer require wonderwp/customposttype` (PHP ^8.3, WordPress 7)

Create `includes/PostTypes/BookPostType.php` in your plugin:

```php
<?php

namespace MyVendor\Plugin\Library\PostTypes;

use WonderWp\Component\CPT\Definition\AbstractCustomPostType;
use WonderWp\Component\CPT\Traits\HasCustomTypeDefinitions;
use WonderWp\Component\CPT\Traits\HasCustomTypeDefinitionsInterface;

class BookPostType extends AbstractCustomPostType implements HasCustomTypeDefinitionsInterface
{
    use HasCustomTypeDefinitions;

    public static function provideKey(): string
    {
        return 'book';
    }

    public static function provideArgs(): array
    {
        return ['label' => 'Books', 'public' => true, 'has_archive' => true, 'rewrite' => ['slug' => 'books']];
    }
}
```

That's all. When your plugin manager runs, the framework scans `includes/PostTypes/` on `init` and calls `register_post_type('book', …)` for you.
Flush the permalinks once (Settings › Permalinks › Save) so that `/books/` resolves.

## Key concepts

- **Definition** — a class that holds the post type key and its `register_post_type()` args. One file per post type. → [Defining a post type](01_Defining_a_post_type.md)
- **Automatic discovery** — every definition placed in `includes/PostTypes/` is found and registered, for each plugin. → [Automatic discovery](02_Automatic_discovery.md)
- **Extra rewrite slugs** — `rewrite.slugs` makes single posts reachable under several URL bases, without breaking archive pagination. → [Rewrite slugs and archives](03_Rewrite_slugs_and_archives.md)
- **Repository** — a `PostRepository` subclass bound to your post type key, to fetch its posts. → [Querying with the repository](04_Querying_with_the_repository.md)

## Configuration

- **Discovery folder** — set the manager config keys `discoveryPathsRoots` and `customPostTypeService.discoverFolderSuffix` (default: `<path.root>/includes/PostTypes/`). → [Automatic discovery](02_Automatic_discovery.md)
- **Extra and reserved slugs** — use the filters `wonderwp.customposttype.rewrite.slugs`, `wonderwp.customposttype.rewrite.reserved-slugs` and `wonderwp.customposttype.archive.slug`. → [Rewrite slugs and archives](03_Rewrite_slugs_and_archives.md)

Full list of container keys, manager service slots and hooks: [Reference](90_Reference.md)

## Going further

- [Defining a post type](01_Defining_a_post_type.md) — key, args, labels, supports, custom fields
- [Automatic discovery](02_Automatic_discovery.md) — how definitions are found, discovery rules, changing the folder
- [Rewrite slugs and archives](03_Rewrite_slugs_and_archives.md) — extra slugs, reserved slugs, archive pagination
- [Querying with the repository](04_Querying_with_the_repository.md) — the CPT repository and its queries
- [Overriding the registration service](05_Overriding_the_registration_service.md) — rarely needed: replace the default service to add behaviour around registration, or register definitions by hand
- [Reference](90_Reference.md) — container keys, service slots, hooks, public API
- [Upgrading](99_Upgrading.md) — from the deprecated `CustomPostType`, `CustomPostTypeService` and `CustomPostTypePublicController`

## See also

- [Repository](../04_Repository/index.md) — `PostRepository`, the base class of your CPT repository
- [Generator](../../02_Creating_a_plugin/02_Generator.md) — generate a plugin with a post type, its definition and its repository
- [wonderwp/taxonomy](https://github.com/wonderwp/Taxonomy) and [wonderwp/custom-fields](https://github.com/wonderwp/CustomFields) — taxonomies and post metas
