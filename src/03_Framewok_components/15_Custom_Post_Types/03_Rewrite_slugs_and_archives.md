# Rewrite slugs and archives

This page shows how to serve the posts of a type under several URL bases, and how the package keeps archive pagination working.

## Prerequisites

- A [definition](01_Defining_a_post_type.md) registered by [automatic discovery](02_Automatic_discovery.md).
- Pretty permalinks enabled. After any change to slugs, flush the rewrite rules, for example by saving Settings › Permalinks.

## Serving single posts under several slugs

WordPress sets the URL base of a post type with the [rewrite](https://developer.wordpress.org/reference/functions/register_post_type/#rewrite) arg:

```php
'rewrite' => ['slug' => 'books'],
```

WonderWp lets you add a `slugs` array to this `rewrite` arg. Your single posts are then also reachable under each of these slugs.
This is useful for multilingual sites, for example:

```php
'rewrite' => [
    'slug'  => 'books',
    'slugs' => ['livres', 'libros'],
],
```

With this declaration, `/books/my-book/`, `/livres/my-book/` and `/libros/my-book/` all display the same post.

What the service does with `slugs`:

- it removes `slugs` from the args before passing them to `register_post_type()`;
- for each extra slug, it adds two rules on top of the WordPress rules: a single post rule (`<slug>/<post-name>/`, with an optional page number) and a paginated one (`<slug>/<post-name>/page/<n>/`);
- extra slugs only serve single posts. The archive stays on the main slug: `/livres/` is not an archive.

Use plain slugs (lowercase letters, digits, dashes): extra slugs are inserted in the rewrite rules as they are.

## Changing the extra slugs from outside the definition

The `wonderwp.customposttype.rewrite.slugs` filter receives the extra slugs and the definition. Return the slugs to use, or an empty array to add no rule:

```php
<?php

use WonderWp\Component\CPT\Definition\CustomPostTypeInterface;

add_filter('wonderwp.customposttype.rewrite.slugs', function (array $slugs, CustomPostTypeInterface $customPostType): array {
    if ($customPostType->getKey() === 'book') {
        return ['livres'];
    }

    return $slugs;
}, 10, 2);
```

The filter only runs for definitions that declare a non-empty `rewrite.slugs`: it can change or remove extra slugs, not add some to a post type that has none.

## Archives and pagination

When a post type has an archive (`has_archive`), the archive and the single posts share the same URL base: `/books/` for the archive, `/books/my-book/` for a post.
Without care, `/books/page/2/` could be read as a post named `page`, and return a 404.

The service prevents this. On the `rewrite_rules_array` filter, it rewrites the single post rules of the post types that have an archive, so that they skip some reserved sub-slugs: `page` and `feed` by default.
The extra slug rules get the same protection when the extra slug is also an archive slug.

The archive slugs protected for a post type are:

- the `has_archive` arg, when it is a string;
- `rewrite.slug`, when `has_archive` is set;
- the post type's own key, sanitized, when `has_archive` is truthy but neither of the above is a string — WordPress falls back to the key for the archive URL too, so the protection follows it;
- the value returned by the `wonderwp.customposttype.archive.slug` filter.

The patch targets the single post rules that WordPress builds with the post type key as query var, which is the default. If you set a custom `query_var`, these rules are left as they are.

## Adjusting reserved and archive slugs

Two filters let you adjust this behaviour:

- `wonderwp.customposttype.rewrite.reserved-slugs` (`array $reservedSlugs`, `CustomPostTypeInterface $customPostType`): the sub-slugs that must never be read as a post name under an archive slug;
- `wonderwp.customposttype.archive.slug` (`string $archiveSlug`, `CustomPostTypeInterface $customPostType`, `array $args`): an additional archive slug to protect, when your archive is served under another URL base.

For example, to keep `/books/authors/` for a custom archive view:

```php
<?php

use WonderWp\Component\CPT\Definition\CustomPostTypeInterface;

add_filter('wonderwp.customposttype.rewrite.reserved-slugs', function (array $reservedSlugs, CustomPostTypeInterface $customPostType): array {
    if ($customPostType->getKey() === 'book') {
        $reservedSlugs[] = 'authors';
    }

    return $reservedSlugs;
}, 10, 2);
```

Reserved slugs and archive slugs go through `sanitize_title()` before they are used in the rules.

## See also

- [Defining a post type](01_Defining_a_post_type.md) — the other args of a definition
- [Reference](90_Reference.md) — the hooks table
- [Rewrite API](https://developer.wordpress.org/apis/rewrite/) — how WordPress matches URLs
