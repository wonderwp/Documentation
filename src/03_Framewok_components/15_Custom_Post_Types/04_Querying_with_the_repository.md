# Querying with the repository

This page shows how to fetch the posts of your custom post type through a repository.

## Prerequisites

- A registered post type (see [Defining a post type](01_Defining_a_post_type.md)).
- The [wonderwp/repository](../04_Repository/index.md) package, which provides `PostRepository`.

## The CPT repository

A CPT repository extends `WonderWp\Component\Repository\PostRepository`, which implements `WonderWp\Component\Repository\RepositoryInterface`. It sets the `POST_TYPE` constant to the key of your post type:

```php
<?php

namespace MyVendor\Plugin\Library\Repository;

use WonderWp\Component\Repository\PostRepository;

class BookRepository extends PostRepository
{
    const POST_TYPE = 'book';
}
```

By convention it lives in `includes/Repository/`. The [generator](../../02_Creating_a_plugin/02_Generator.md) creates it for you when you generate a CPT plugin, next to the definition in `includes/PostTypes/`.

## Registering it in the manager

Register the repository under the reserved name `ServiceInterface::REPOSITORY_SERVICE_NAME`, in your manager's `register()` method:

```php
$this->addService(ServiceInterface::REPOSITORY_SERVICE_NAME, function () {
    return new BookRepository();
});
```

Then retrieve it wherever you have the manager, in a controller for example:

```php
/** @var BookRepository $repository */
$repository = $this->manager->getService(ServiceInterface::REPOSITORY_SERVICE_NAME);
```

## Fetching posts

```php
// Every published book
$books = $repository->findAll();

// One book by ID, or null
$book = $repository->find(42);

// Books matching WP_Query criteria, ordered, with a limit and an offset
$books = $repository->findBy(['author' => 123], ['date' => 'DESC'], 10, 20);

// The first matching book, or null
$book = $repository->findOneBy(['name' => 'my-book']);
```

- `findBy(array $criteria, ?array $orderBy = null, ?int $limit = null, ?int $offset = null)` takes the same criteria as [WP_Query](https://developer.wordpress.org/reference/classes/wp_query/#parameters), and passes them to `get_posts()`. `post_type` defaults to `POST_TYPE`. Without a limit, all matching posts are returned.
- `$orderBy` maps an `orderby` value to an order: `['date' => 'DESC']`, or several entries.
- `findAll()` returns every published post of the type.

The full API is described on the [Repository](../04_Repository/index.md) page.

## Security considerations

The repository passes your criteria to `get_posts()` as they are, and checks no permission:

- **Criteria from the request.** If you build criteria from request data (a filter form, query parameters, shortcode attributes), copy only the keys you expect, such as a search term or a term ID. Never pass `post_status`, `post_type`, `posts_per_page`, `numberposts` or `perm` from the request: an explicit `post_status` lists drafts, private and trashed posts to whoever sends it.
- **Pagination.** Bound the page number and the page size you compute from the request, and always pass a limit: without one, `findBy()` returns every matching post.
- **Fetching by ID.** `find($id)` returns the post whatever its status or type. Before displaying a post whose ID comes from a user, check its type, its status (`get_post_status()`) and, if it is not public, `current_user_can('read_post', $id)`. Respect `post_password_required()` too.
- **Rendering.** Posts and request values reach your views raw. Escape every output with `esc_html()`, `esc_attr()`, `esc_url()` or `wp_kses_post()`.

## See also

- [Repository](../04_Repository/index.md) — the repository component
- [Upgrading](99_Upgrading.md) — the deprecated `CustomPostTypePublicController`, which used the repository to list posts
