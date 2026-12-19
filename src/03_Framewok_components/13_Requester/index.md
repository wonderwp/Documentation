# HTTP requester

The `wonderwp/http` package gives your plugins a small HTTP client to call remote APIs, built on the WordPress HTTP API.
A ready-to-use requester is in the container under `wwp.http.requester`: there is no client to build, nothing to register and no `wp_remote_*()` array to unpack.

## When to use it

- Your plugin calls a remote API or web service from PHP: a catalogue, a CRM, a geocoding service…
- You want a typed `Response` (`isOk()`, `getStatus()`, `getBody()`) instead of the arrays returned by `wp_remote_get()`.
- You want to swap the HTTP layer with a fake in your unit tests, through `RequesterInterface`.
- To expose endpoints to your own JavaScript, use [wonderwp/api](../10_Ajax/index.md). To read the current incoming request, use [Http Foundation](../04_Http_Foundation/index.md).

## Quick start

`composer require wonderwp/http` (PHP ^8.3, WordPress 7)

Create `includes/Service/BookCatalogClient.php` in your plugin:

```php
<?php

namespace MyVendor\Plugin\Library\Service;

use WonderWp\Component\Http\RequesterInterface;

class BookCatalogClient
{
    public function __construct(private RequesterInterface $requester)
    {
    }

    public function findByIsbn(string $isbn): ?array
    {
        $response = $this->requester->get(
            'https://openlibrary.org/isbn/' . rawurlencode($isbn) . '.json',
            ['Accept' => 'application/json']
        );

        return $response->isOk() ? json_decode((string) $response->getBody(), true) : null;
    }
}
```

Then hand it the requester, in your plugin manager's `register()` method:
`$this->addService('bookCatalog', fn () => new BookCatalogClient($container['wwp.http.requester']));`

That's all. The requester sends a `GET` through `WP_Http`, and turns the answer, or the network error, into a `WonderWp\Component\Http\Response`.

## Key concepts

- **Requester** — the object that sends requests: `get()`, `post()`, `put()`, `delete()`, `head()`, `options()`. The default one is shared in the container, safe by default against internal addresses. → [Making requests](01_Making_requests.md)
- **Request options** — timeout, SSL checks, redirects, and whether to allow internal addresses for this call: set per request with `Request::setOptions()`, or through the WordPress HTTP filters. → [Making requests](01_Making_requests.md)
- **Redirects** — the requester follows them itself. A same-origin redirect keeps your headers and body; a cross-origin one never does. → [Making requests](01_Making_requests.md)
- **Response** — status helpers, headers and body. A network failure is a `Response` too, readable with `isNetworkError()`. → [Reading responses](02_Reading_responses.md)
- **Header names** — `getHeader()` is case-insensitive: `getHeader('content-type')` and `getHeader('Content-Type')` return the same value. → [Reading responses](02_Reading_responses.md)

## Configuration

- **Timeout, SSL checks, redirects, user agent** — per call, with `$request->setOptions(['timeout' => 15])`, or through the WordPress filter `http_request_args` for every HTTP call of the site. → [Making requests](01_Making_requests.md)
- **Refusing internal or private addresses** — on by default (`reject_unsafe_urls`); disable it for a trusted call with `$request->setOptions(['reject_unsafe_urls' => false])`. → [Making requests](01_Making_requests.md)

Full list of container keys, manager service slots and hooks: [Reference](90_Reference.md)

## Going further

- [Making requests](01_Making_requests.md) — getting the requester, verbs, headers, bodies, request options, security
- [Reading responses](02_Reading_responses.md) — status helpers, headers, body, network errors
- [Overriding the requester](03_Overriding_the_requester.md) — rarely needed: replace the default requester for the whole site, or fake it in your unit tests
- [Reference](90_Reference.md) — container keys, hooks, public API
- [Upgrading](99_Upgrading.md) — breaking changes: safe-by-default requests, redirects, network errors, native types

## See also

- [Dependency Injection](../01_Dependency_Injection/index.md) — how the container works, and why to inject the requester rather than fetch it everywhere
- [Plugin manager](../../02_Creating_a_plugin/03_Plugin_architecture/04_Plugin_Manager.md) — registering your own services
- [WordPress HTTP API](https://developer.wordpress.org/plugins/http-api/) — the layer the default requester is built on
