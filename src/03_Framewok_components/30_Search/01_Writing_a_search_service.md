# Writing a search service

This page shows how to add your own content to the shared search, by registering one service in your plugin manager.

## The manager slot

A search service is any class implementing `SearchServiceInterface`: a name, and `getMarkup($query, $opts)`, which returns ready-to-print markup for that query. In your plugin manager's `register()` method:

```php
<?php

use WonderWp\Component\DependencyInjection\Container;
use WonderWp\Component\PluginSkeleton\AbstractManager;
use WonderWp\Component\Service\ServiceInterface;
use MyVendor\Plugin\Library\Service\BookSearchService;

class LibraryManager extends AbstractManager
{
    public function register(Container $container)
    {
        $this->addService(ServiceInterface::SEARCH_SERVICE_NAME, fn () => new BookSearchService($this));
    }
}
```

There is nothing else to write: no engine, no renderer, no result objects. When the manager runs, `wonderwp/search` reads the `search` slot and adds your service to the shared engine behind the `wwp.search.engine` container key, which every plugin's services end up in. A manager with no `search` slot is simply skipped — the package never requires one.

## Building the markup yourself

For a service unrelated to WordPress posts (an external API, a flat file), implement `SearchServiceInterface` directly:

```php
<?php

namespace MyVendor\Plugin\Library\Service;

use WonderWp\Component\Search\Service\AbstractSearchService;

class FaqSearchService extends AbstractSearchService
{
    public function getMarkup($query, array $opts = [])
    {
        // Your own lookup and your own markup, built however you like.
        return '<div class="faq-results">…</div>';
    }
}
```

## Building it from a result set

Most services return a list of same-shaped items: a title, a thumbnail, a link, some content. `AbstractSetSearchService` handles the result set and its rendering for you — you only describe where the data comes from:

```php
<?php

namespace MyVendor\Plugin\Library\Service;

use WonderWp\Component\Search\Service\AbstractSetSearchService;
use WonderWp\Component\Search\Result\SearchResultInterface;
use WonderWp\Component\DependencyInjection\Container;

class EventSearchService extends AbstractSetSearchService
{
    protected function giveSetName()
    {
        return 'event-set';
    }

    protected function giveSetLabel()
    {
        return __('Events', 'my-plugin');
    }

    protected function giveSetTotalCount($query, array $opts = [])
    {
        return count($this->findMatchingEvents($query));
    }

    protected function giveSetResults($query, array $opts = [])
    {
        $results = [];
        foreach ($this->findMatchingEvents($query) as $event) {
            /** @var SearchResultInterface $res */
            $res = Container::getInstance()['wwp.search.result'];
            $results[] = $res->setTitle($event->title)->setLink($event->url);
        }

        return $results;
    }

    private function findMatchingEvents($query)
    {
        // Your own lookup.
        return [];
    }
}
```

`giveSetTotalCount()` is called first; `giveSetResults()` is only called when it returns more than `0`. Both receive the same `$opts` the caller passed to `getMarkup()`.

If your content lives in `wp_posts`, you do not need to write this yourself: `AbstractPostSearchService` already implements `giveSetTotalCount()` and `giveSetResults()` with a MySQL `FULLTEXT` query. See [Searching posts with the fulltext engine](02_Searching_posts_with_the_fulltext_engine.md).

## Calling the engine

Wherever you render search results (a template, an admin-ajax action), call the shared engine rather than your service directly, so that every plugin's results are merged:

```php
<?php

use WonderWp\Component\DependencyInjection\Container;

$markup = Container::getInstance()['wwp.search.engine']->renderResults($_GET['s'] ?? '', [
    'limit'  => 10,
    'offset' => 0,
]);
```

`$opts['limit']` and `$opts['offset']` are required by `AbstractPostSearchService` (see next page); other services are free to ignore them. Pass `$servicesNames` as a third argument to render only some of the registered services, by the name given to `setName()`.

## See also

- [Searching posts with the fulltext engine](02_Searching_posts_with_the_fulltext_engine.md) — the ready-made post/attachment implementation
- [Rendering results](03_Rendering_results.md) — what the default renderer does with a result set
- [Services](../../02_Creating_a_plugin/04_Services/index.md) and [Plugin manager](../../02_Creating_a_plugin/03_Plugin_architecture/04_Plugin_Manager.md) — how services plug into a plugin
