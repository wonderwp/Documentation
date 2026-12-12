# Search

The `wonderwp/search` package merges full-text, relevance-ranked search results from several plugins into one results page.
Register a search service in your plugin manager: it is picked up automatically by a shared search engine. There is no engine to write and nothing else to wire in the container.

## When to use it

- You want MySQL `FULLTEXT` search (`MATCH … AGAINST`) over one or more WordPress post types, with relevance ranking.
- Several plugins each expose their own content to search: every service registered, across every plugin, is merged into one call.
- Your content is not in `wp_posts` (an external index, an API): implement `SearchServiceInterface` yourself — only `getMarkup()` is required.
- For a single plugin's own `WP_Query`-based search with no ranking or merging, WordPress' own `s` query var is simpler.

## Quick start

`composer require wonderwp/search` (PHP ^8.3, WordPress 7)

Create `includes/Service/BookSearchService.php` in your plugin:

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

Then register it once, in your plugin manager's `register()` method:
`$this->addService(ServiceInterface::SEARCH_SERVICE_NAME, fn () => new BookSearchService($this));`

That's all. When your plugin manager runs, the framework adds your service to the shared engine; call `$container['wwp.search.engine']->renderResults($query, ['limit' => 10, 'offset' => 0])` to get the markup.

## Key concepts

- **Search service** — a class implementing `SearchServiceInterface`, registered under the `search` slot of your manager. → [Writing a search service](01_Writing_a_search_service.md)
- **Shared engine** — the `wwp.search.engine` container singleton that every manager's `search` service is added to automatically. → [Writing a search service](01_Writing_a_search_service.md)
- **Fulltext post search** — `AbstractPostSearchService`, a ready-made service for `wp_posts`. → [Searching posts with the fulltext engine](02_Searching_posts_with_the_fulltext_engine.md)
- **Result sets and rendering** — a named, labelled group of results, turned into markup by the shared renderer. → [Rendering results](03_Rendering_results.md)

## Configuration

- **Searchable post statuses** — filter `wwp-search.post_search.searchable_post_status`. → [Searching posts with the fulltext engine](02_Searching_posts_with_the_fulltext_engine.md)
- **The query before it becomes SQL** — filter `AbstractPostSearchService.query`. → [Searching posts with the fulltext engine](02_Searching_posts_with_the_fulltext_engine.md)
- **Combined markup and the "no result" message** — filters `search.engine.render.results` and `wwp.search.noresult`. → [Rendering results](03_Rendering_results.md)

Full list of container keys, manager service slots and hooks: [Reference](90_Reference.md)

## Going further

- [Writing a search service](01_Writing_a_search_service.md) — the manager slot, building from a result set, calling the engine
- [Searching posts with the fulltext engine](02_Searching_posts_with_the_fulltext_engine.md) — `AbstractPostSearchService`, the query, security considerations
- [Rendering results](03_Rendering_results.md) — views, pagination, highlighting
- [Overriding the default components](04_Overriding_the_default_components.md) — rarely needed: replace the shared engine, renderer or result objects
- [Reference](90_Reference.md) — container keys, service slots, hooks, public API
- [Upgrading](99_Upgrading.md) — breaking changes from this release's security and cleanup pass

## See also

- [Medias](../07_Medias/index.md) — `getFeaturedImage()`, used to set a post result's thumbnail
- [Dependency Injection](../01_Dependency_Injection/index.md) — the container behind `wwp.search.*`
- [Services](../../02_Creating_a_plugin/04_Services/index.md) and [Plugin manager](../../02_Creating_a_plugin/03_Plugin_architecture/04_Plugin_Manager.md) — how a search service plugs into a plugin
