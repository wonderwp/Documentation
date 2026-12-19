# Searching posts with the fulltext engine

`AbstractPostSearchService` is the ready-made search service for `wp_posts`: it implements the query, the counting and the mapping to `SearchResultInterface` for you.

## Extending it

```php
<?php

namespace MyVendor\Plugin\Library\Service;

use WonderWp\Component\Search\Service\PostSearchService;

class BookSearchService extends PostSearchService
{
    protected function giveSetLabel()
    {
        return __('Books', 'my-plugin');
    }
}
```

`PostSearchService` sets `POST_TYPE` to `'post'`; use `AttachmentSearchService` for `'attachment'`, or extend `AbstractPostSearchService` directly and set your own `POST_TYPE` constant to search a custom post type. `giveSetLabel()` is the only method you must write — `giveSetName()`, `giveSetTotalCount()` and `giveSetResults()` already come from `AbstractPostSearchService`. Register the class [as any other search service](01_Writing_a_search_service.md).

## What the query does

On every call, the service builds one SQL query against `$wpdb->posts`, through `$wpdb->prepare()`:

- it matches `post_title`, `post_content`, `post_excerpt` and `post_name` with MySQL's `MATCH ... AGAINST (… IN BOOLEAN MODE)`, wrapping the query in `*…*` so partial words match;
- it restricts `post_type` to `static::POST_TYPE`;
- it restricts `post_status` to `publish`, plus `private` only when the current visitor can read private posts for every searched type (mirroring `WP_Query`), plus `inherit` for attachments;
- it excludes password-protected posts (`post_password = ''`), and — for attachments — ones whose parent is not itself publicly readable;
- for `SELECT`, it orders by the match `score`, descending.

A row is turned into a result with `setTitle()`, `setContent()` (the excerpt, then `post_content` run through WordPress' `the_content` filter), `setThumb()` (the post's featured image, see the note below) and `setLink()` (`get_permalink()`).

This requires a `FULLTEXT` index on the columns above. WordPress' default `wp_posts` table has one (`post_title`); without a full `FULLTEXT` index across all four columns, `MATCH … AGAINST` either fails or silently ignores the missing columns, depending on the MySQL version.

## Changing what is searched

- **Indexed fields** — override `getIndexedFields()` (default: `post_title`, `post_content`, `post_excerpt`, `post_name`) to match on fewer or different columns.
- **Post statuses** — the filter `wwp-search.post_search.searchable_post_status`, to widen or narrow the default (an empty return value falls back to `publish` only). See Security considerations below.
- **The query array** — the filter `AbstractPostSearchService.query`, applied just before the array becomes SQL. It carries `select`, `from`, `where` and `orderby` as arrays of SQL fragments; return an edited array to add a clause.

Full signatures: [Reference](90_Reference.md).

## Pagination

`giveSetResults()` appends `LIMIT %d OFFSET %d` (through `$wpdb->prepare()`) to the query, from `$opts['limit']` and `$opts['offset']`: both are cast to integer and defended against negative values, and default to `10` and `0` when absent. Counting (`giveSetTotalCount()`) does not need them, but fetching the rows does.

## Security considerations

- **The search text, post statuses, post types and pagination all reach SQL through `$wpdb->prepare()`.** `getQueryBuilder()` never concatenates a value it did not build itself into the query string. A filter added on `AbstractPostSearchService.query` that injects a condition built from an input (your own, or the visitor's) must go through `$wpdb->prepare()` itself — the array it receives already carries prepared fragments, not raw SQL.
- **Only what the visitor may read is searched.** Private posts are only included when the current visitor can read private posts for every post type being searched (`current_user_can($postType->cap->read_private_posts)`, mirroring `WP_Query`); password-protected posts are always excluded, regardless of status. If `wwp-search.post_search.searchable_post_status` returns an empty array, the service falls back to `publish` rather than removing the status condition.
- **The highlight matches the search term literally.** `highlightSearchTerm()` (see [Rendering results](03_Rendering_results.md)) quotes the term with `preg_quote()` before using it in a pattern: a `#`, `(` or other PCRE metacharacter in the search is matched as itself, not interpreted.
- **The featured image can still come from the wrong post.** `mapToRes()` calls `Medias::getFeaturedImage($post)` with the result's own post, but [`getFeaturedImage()`](../07_Medias/02_Getting_a_post_featured_image.md) reads the **global** `$post` first, regardless of the argument, whenever that global carries a `post_featured_image` property (set by a plugin's virtual-page controller — see the Medias guide). In that case, every result in the set shows the same, wrong thumbnail. The fix (`getFeaturedImage()` preferring its argument) belongs to `wonderwp/media` (MEDIA-001); until it ships, treat `getThumb()`, `getLink()`, `getTitle()` and `getContent()` as raw values and escape them in your own renderer.

## See also

- [Writing a search service](01_Writing_a_search_service.md) — registering the service
- [Rendering results](03_Rendering_results.md) — the highlight and the pagination of the markup
- [Getting a post's featured image](../07_Medias/02_Getting_a_post_featured_image.md) — why `getFeaturedImage()` can return the wrong image
- [Reference](90_Reference.md) — the `AbstractPostSearchService.query` and `wwp-search.post_search.searchable_post_status` filters in full
