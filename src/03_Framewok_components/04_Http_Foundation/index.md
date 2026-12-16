# Http Foundation

The `wonderwp/http-foundation` package gives you one shared `Request` object, built on [Symfony HttpFoundation](https://symfony.com/doc/7.4/components/http_foundation.html), to read query strings, form fields, cookies, uploaded files and the session, plus a small `Result` object to return a code and data.
Your controllers already receive the request in `$this->request`: there is nothing to create, register or wire.

## When to use it

- You read a query string parameter or a form field in a controller, a service or a view, instead of touching `$_GET` or `$_POST`.
- You keep a value or a one-time message (flash) across two requests of the same visitor.
- You return a status code and some data from a service, for example to an admin-ajax action of [wonderwp/api](../10_Ajax/index.md).
- To call a remote URL from PHP, use the [requester of wonderwp/http](../13_Requester/index.md). In a REST endpoint, read the `WP_REST_Request` that WordPress passes you instead.

## Quick start

`composer require wonderwp/http-foundation` (PHP ^8.3, WordPress 7). The package is installed with the framework: you rarely require it yourself.

In a front-end controller of your plugin:

```php
<?php

namespace MyVendor\Plugin\Library\Controller;

use WonderWp\Component\PluginSkeleton\Controller\AbstractPluginFrontendController;

class LibraryPublicController extends AbstractPluginFrontendController
{
    public function defaultAction(array $attributes = [])
    {
        // /books/?term=dune : "dune", or "" when the parameter is missing
        $term  = sanitize_text_field($this->request->query->getString('term'));
        $books = get_posts(['post_type' => 'book', 's' => $term]);

        return $this->renderView('list', ['books' => $books, 'term' => $term]);
    }
}
```

That's all. The controller receives the shared request when it is built: no `$_GET`, nothing to inject.
Anywhere else (a service, a view, a hook callback), `\WonderWp\Component\HttpFoundation\Request::getInstance()` returns the same object.

## Key concepts

- **The shared request** — one `Request` per HTTP request, built from the PHP globals the first time it is asked for. → [Reading request data](01_Reading_request_data.md)
- **Parameter bags** — `query` (URL), `request` (POST body), `cookies`, `files`, `headers`, `server`. Values are raw: you sanitize and escape them. → [Reading request data](01_Reading_request_data.md)
- **Session** — a Symfony session attached to the request, started only when you use it. → [Using the session](02_Using_the_session.md)
- **Result** — a code and an array of data, serialized as `{"code":…,"data":…}`. → [Returning a Result](03_Returning_a_Result.md)

## Configuration

No configuration. The request is built from the PHP globals; the session keeps PHP's native `cache_limiter`/`cache_expire`, with `HttpOnly`/`SameSite`/`Secure` cookie flags set automatically. → [Using the session](02_Using_the_session.md)

Full list of container keys, manager service slots and hooks: [Reference](90_Reference.md)

## Going further

- [Reading request data](01_Reading_request_data.md) — the shared request, parameter bags, typed getters, slashes, malformed input
- [Using the session](02_Using_the_session.md) — when the session starts, values and flash messages, cache headers
- [Returning a Result](03_Returning_a_Result.md) — code and data, JSON output, extending `Result`
- [Reference](90_Reference.md) — container keys, service slots, hooks, public API
- [Upgrading](99_Upgrading.md) — from 1.x: Symfony 7.4, PHP 8.3, the request now built once

## See also

- [API](../10_Ajax/index.md) — admin-ajax actions get the request in `$this->request` and answer with a `Result`
- [Routing](../03_Routing/index.md) — the router reads the method of this request and adds the route placeholders to its `query` bag
- [Symfony HttpFoundation documentation](https://symfony.com/doc/7.4/components/http_foundation.html) — every method of the request, the bags and the session
