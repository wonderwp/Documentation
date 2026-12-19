# Rendering results

Every service built on `AbstractSetSearchService` hands its result set to the renderer behind the `wwp.search.renderer` container key. This page describes what the default renderer, `SearchResultSetsRenderer`, does with it.

## Views

Pass `$opts['view']`:

- not set, or anything else than `'list'` — a short "extract" view: the set's results, and a "see all results" link once the count exceeds `$opts['limit']`.
- `'list'` — a back-to-results link, the results, then pagination.

```php
<?php

$markup = $container['wwp.search.engine']->renderResults($query, [
    'limit'  => 10,
    'offset' => ($page - 1) * 10,
    'page'   => $page,
    'view'   => 'list',
]);
```

`$opts['page']` and `$opts['limit']` are required for the `'list'` view's pagination links.

## Pagination requires a theme component

The `'list'` view builds its pagination links with `WonderWp\Theme\Core\Component\PaginationComponent`, read from the container key `wwp.theme.component.pagination`. Neither the class nor the container key belong to `wonderwp/search`, and the package does not declare a dependency that would provide them: the consuming theme must register that key itself before a `'list'` view is rendered. Without it, the list is still rendered — with the back-to-results link but no pagination — instead of failing. Using only the default "extract" view (no `$opts['view']`) does not need it either way.

The same view also calls `__('back.to.results', WWP_THEME_TEXTDOMAIN)` and `__('see.all.results', WWP_THEME_TEXTDOMAIN)`: `WWP_THEME_TEXTDOMAIN` must be a constant defined by the theme.

## Markup per result

For each result, `getSingleResultMarkup()` prints, in order: a link (if `getLink()` is not empty), the title with the search term highlighted, and the content — built from the first ~140 characters around the first match of the query, accents stripped for the search, with the term highlighted there too.

## No result

When a set's `getTotalCount()` is `0`, it is skipped entirely. When no service produced any set (an empty or falsy query, or every set empty), the whole markup is the output of `getNoResultMarkup()`, which applies the `wwp.search.noresult` filter to the string `'No result'`.

## Security considerations

- Every renderer output is escaped at print time: the title goes through `wp_strip_all_tags()` then `esc_html()`, the excerpt through `esc_html()`, the link through `esc_url()`, and `$opts['view']` / `$opts['class']` through `sanitize_html_class()` / `esc_attr()`. You do not need to escape `setTitle()` / `setContent()` / `setLink()` yourself before handing a result to this renderer.
- The highlight, `highlightSearchTerm()`, matches the search term literally (`preg_quote()`'d) against the already-escaped text: a `#`, `(` or other PCRE metacharacter in the query is treated as itself, not as part of the pattern. See [Searching posts with the fulltext engine](02_Searching_posts_with_the_fulltext_engine.md).
- A renderer of your own, implementing `SearchResultsRendererInterface` directly, is responsible for its own escaping — nothing in `SearchResultInterface` guarantees the values are safe to print unescaped.

## See also

- [Writing a search service](01_Writing_a_search_service.md) — producing the result set this page renders
- [Searching posts with the fulltext engine](02_Searching_posts_with_the_fulltext_engine.md) — the highlighted query and its security considerations
- [Overriding the default components](04_Overriding_the_default_components.md) — replacing this renderer
- [Reference](90_Reference.md) — the `wwp.search.noresult` and `search.engine.render.results` filters
