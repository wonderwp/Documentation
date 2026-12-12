# Defining a post type

This page shows how to write the definition class of a custom post type: its key, its args, its labels and its supported features.

## The definition class

A definition holds what you would pass to [register_post_type()](https://developer.wordpress.org/reference/functions/register_post_type/): a key and an array of args. It never registers itself: once it sits in `includes/PostTypes/`, [automatic discovery](02_Automatic_discovery.md) registers it.

Here is a definition for a `book` post type, placed in `includes/PostTypes/BookPostType.php`:

```php
<?php

namespace MyVendor\Plugin\Library\PostTypes;

use WonderWp\Component\CPT\Definition\AbstractCustomPostType;
use WonderWp\Component\CPT\Traits\HasCustomTypeDefinitions;
use WonderWp\Component\CPT\Traits\HasCustomTypeDefinitionsInterface;
use WonderWp\Component\CPT\Traits\HasLabels;
use WonderWp\Component\CPT\Traits\HasLabelsInterface;
use WonderWp\Component\CPT\Traits\HasSupportInterface;

class BookPostType extends AbstractCustomPostType implements HasCustomTypeDefinitionsInterface, HasLabelsInterface
{
    use HasCustomTypeDefinitions;
    use HasLabels;

    public static function provideKey(): string
    {
        return 'book';
    }

    public static function provideArgs(): array
    {
        return [
            'labels'       => static::provideLabels(),
            'public'       => true,
            'has_archive'  => true,
            'show_in_rest' => true,
            'supports'     => [
                HasSupportInterface::TITLE,
                HasSupportInterface::EDITOR,
                HasSupportInterface::THUMBNAIL,
            ],
            'rewrite'      => ['slug' => 'books'],
        ];
    }

    public static function provideLabels(): array
    {
        static::$labels = [
            'name'          => __('Books', 'my-textdomain'),
            'singular_name' => __('Book', 'my-textdomain'),
        ];

        return static::getLabels();
    }
}
```

The sections below go through each building block.

## Key and args

`WonderWp\Component\CPT\Definition\AbstractCustomPostType` implements `WonderWp\Component\CPT\Definition\CustomPostTypeInterface`. It stores:

- the **key** (`getKey()`, `setKey()`): the post type name passed to `register_post_type()`. It must not exceed 20 characters and may only contain lowercase alphanumeric characters, dashes and underscores. Otherwise WordPress refuses it and the post type is [not registered](02_Automatic_discovery.md);
- the **args** (`getArgs()`, `setArgs()`, plus `getArg()` and `setArg()` for a single one): the array passed to `register_post_type()`. Any argument WordPress accepts can go there.

Its constructor takes both: `new SomePostType('book', [...])`. The base class sets no default args: everything WordPress should receive goes in your array.

WonderWp adds one argument of its own, `rewrite.slugs`, which makes single posts reachable under extra URL bases. It is removed before the args reach WordPress. See [Rewrite slugs and archives](03_Rewrite_slugs_and_archives.md).

## A constructor without arguments

Automatic discovery instantiates each definition with `new $className()`, without arguments.
The `WonderWp\Component\CPT\Traits\HasCustomTypeDefinitions` trait provides that constructor: it reads the key from `provideKey()` and the args from `provideArgs()`. These two static methods are required by `WonderWp\Component\CPT\Traits\HasCustomTypeDefinitionsInterface`.

If you don't use the trait, make sure your definition can be built without constructor arguments. Otherwise it can't be discovered.

## Labels

The `WonderWp\Component\CPT\Traits\HasLabels` trait stores the labels in a static `$labels` property, and gives you `getLabels()` and `getLabel(string $key)`.
`WonderWp\Component\CPT\Traits\HasLabelsInterface` also requires a `provideLabels(): array` method. The trait does not implement it, so you write it yourself: fill `static::$labels`, then return `static::getLabels()`.
Calling it from `provideArgs()` keeps the labels next to the other args.

The available labels are listed in [get_post_type_labels()](https://developer.wordpress.org/reference/functions/get_post_type_labels/). For a quick definition, the single `label` arg is enough.

## Supported features

`WonderWp\Component\CPT\Traits\HasSupportInterface` holds constants for the `supports` arg: `TITLE`, `EDITOR`, `THUMBNAIL`, `EXCERPT`, `CUSTOM_FIELDS` and `AUTHOR`.
You don't need to implement it: reference its constants directly, as in the example above. Other WordPress features (`comments`, `revisions`, `page-attributes`…) are passed as plain strings.

## Custom fields

Post metas are not declared in the definition. Declare them:

- with the [wonderwp/custom-fields](https://github.com/wonderwp/CustomFields) component;
- or with [register_post_meta()](https://developer.wordpress.org/reference/functions/register_post_meta/), from a hook on `init`:

```php
<?php

add_action('init', function () {
    register_post_meta('book', 'isbn', [
        'type'              => 'string',
        'single'            => true,
        'show_in_rest'      => true,
        'sanitize_callback' => 'sanitize_text_field',
        'auth_callback'     => function ($allowed, $metaKey, $postId) {
            return current_user_can('edit_post', $postId);
        },
    ]);
});
```

## Security considerations

The args of a definition decide who sees and edits the posts:

- `public`, `publicly_queryable`, `show_in_rest` and `exclude_from_search` expose the posts on the front end and through the REST API. Set them to what the content really needs.
- `capability_type`, `capabilities` and `map_meta_cap` decide which roles can create, edit and delete the posts. Without them, posts use the `post` capabilities.
- A meta registered with `show_in_rest` is readable by anyone who can read the post. Only expose metas meant to be public, and check the capability against the post itself in `auth_callback` (`current_user_can('edit_post', $postId)`), as in the example above. A generic capability such as `edit_posts` does not check the post.

## See also

- [Automatic discovery](02_Automatic_discovery.md) — how definitions get registered
- [Rewrite slugs and archives](03_Rewrite_slugs_and_archives.md) — `rewrite.slugs` and archive pagination
- [Reference](90_Reference.md) — public API of the definition classes and traits
- [register_post_type()](https://developer.wordpress.org/reference/functions/register_post_type/) — the full list of args
