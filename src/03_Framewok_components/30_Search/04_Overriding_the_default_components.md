# Overriding the default components

Most plugins never need this page: writing a search service and registering it, as shown in [Writing a search service](01_Writing_a_search_service.md), is enough. This page is for the rare case where you need to change the shared engine, the renderer, or the result objects themselves — for every plugin on the site at once, since these container keys are shared.

## Replacing a container entry

`wwp.search.engine`, `wwp.search.renderer`, `wwp.search.result` and `wwp.search.set` are defined on `wonderwp.loader.load`, before any plugin manager runs. Redefine the same key later, at a priority that runs after `wonderwp/search`'s own registration (priority `10`):

```php
<?php

use WonderWp\Component\Search\Engine\AbstractSearchEngine;
use WonderWp\Component\Search\Service\SearchServiceInterface;

add_action('wonderwp.loader.load', function (\WonderWp\Component\DependencyInjection\Container $container) {
    $container['wwp.search.engine'] = function () {
        return new class extends AbstractSearchEngine {
            public function renderResults($query, array $opts = [], array $servicesNames = [])
            {
                // Log every search, then delegate to the default behaviour.
                error_log('search: ' . $query);

                return parent::renderResults($query, $opts, $servicesNames);
            }
        };
    };
}, 20);
```

Every plugin manager that later calls `$container['wwp.search.engine']` gets this instance instead of the default `SearchEngine`.

## When this is worth it

- Logging or rate-limiting every search query in one place, across every plugin.
- Replacing `wwp.search.renderer` to change the markup of every service at once, instead of styling the default renderer's HTML with CSS.
- Replacing `wwp.search.result` or `wwp.search.set` to add a property every result or set must carry (they are built through the container precisely so this is possible without touching the services that fetch data).

For anything scoped to one plugin's own content, write a search service instead — it does not require touching a shared container key.

## See also

- [Writing a search service](01_Writing_a_search_service.md) — the default path
- [Rendering results](03_Rendering_results.md) — what the default renderer does
- [Reference](90_Reference.md) — the four container keys and what defines them
