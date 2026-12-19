# Making requests

This page shows how to get the requester, send each kind of request, and set options such as the timeout.

## Getting the requester

The framework defines the requester once, in the container, under `wwp.http.requester`. It is a `WonderWp\Component\Http\WpRequester`, created on first use and then shared: every call to `$container['wwp.http.requester']` returns the same object.

Pass it to the services that need it, from your plugin manager, and type your constructor with the interface:

```php
<?php

namespace MyVendor\Plugin\Library;

use MyVendor\Plugin\Library\Service\BookCatalogClient;
use WonderWp\Component\DependencyInjection\Container;
use WonderWp\Component\PluginSkeleton\AbstractPluginManager;

class LibraryManager extends AbstractPluginManager
{
    public function register(Container $container)
    {
        parent::register($container);

        $this->addService('bookCatalog', fn () => new BookCatalogClient($container['wwp.http.requester']));

        return $this;
    }
}
```

Typing with `WonderWp\Component\Http\RequesterInterface` rather than `WpRequester` lets you hand a fake requester to the service in your unit tests.

The key is defined by the package's `init.php`, on the `wonderwp.loader.load` hook. It exists as soon as the WonderWp loader has run, that is before any plugin manager.

## One method per HTTP verb

Each method takes the URL, an optional array of headers and an optional body, and returns a `WonderWp\Component\Http\Response`:

| Method | Verb |
|---|---|
| `get($uri, array $headers = [], $body = null)` | `GET` |
| `post($uri, array $headers = [], $body = null)` | `POST` |
| `put($uri, array $headers = [], $body = null)` | `PUT` |
| `delete($uri, array $headers = [], $body = null)` | `DELETE` |
| `head($uri, array $headers = [], $body = null)` | `HEAD` |
| `options($uri, array $headers = [], $body = null)` | `OPTIONS` |

Headers are a `name => value` array: `['Accept' => 'application/json', 'Authorization' => 'Bearer ' . $token]`.

## Sending a body

The body is passed as is to `WP_Http`:

- a **string** is sent unchanged. For JSON, encode it yourself and set the content type;
- an **array** is form-encoded (`a=1&b=2`). With `GET` and `HEAD`, WordPress appends it to the URL as a query string instead.

```php
$response = $this->requester->post(
    'https://api.example.com/v2/orders',
    ['Content-Type' => 'application/json', 'Authorization' => 'Bearer ' . $token],
    wp_json_encode(['sku' => 'BOOK-42', 'quantity' => 1])
);
```

## Other verbs: build the request yourself

There is no `patch()` method. Build a `WonderWp\Component\Http\Request` and send it with `doRequest()`:

```php
use WonderWp\Component\Http\Request;

$response = $this->requester->doRequest(
    new Request('PATCH', 'https://api.example.com/v2/orders/42', ['Content-Type' => 'application/json'], wp_json_encode(['quantity' => 2]))
);
```

`createRequest($method, $uri, $headers, $body)` builds the same object, and `Request` has setters (`setHeader()`, `setBody()`…) if you need to change it before sending.

## Redirects

The requester follows redirects itself, up to 5 by default. A redirect to the **same origin** (scheme, host and port) keeps your headers and body. A redirect to **another origin** gets neither: the method is forced to `GET`, so a secret in `Authorization` or in the body never reaches a host you did not call. `301`, `307` and `308` keep the method on the same origin; `302` and `303` switch to `GET`.

If the call still succeeds (a `200` from a CDN that does not require your dropped header, for example), `getHeader()` on the final `Response` may not be what you expected. Check `Response::getRedirectedTo()`: it returns the cross-origin destination that was followed, or `null` if none was. See [Reading responses](02_Reading_responses.md).

To get the redirect itself instead of following it, set `redirection` to `0` (see below): `isRedirect()` is then `true` and `getHeader('location')` has the target.

## Timeout, SSL and other request options

Pass `WP_Http::request()` options for one call with `Request::setOptions()`:

```php
$request = $this->requester
    ->createRequest('GET', 'https://api.example.com/v2/orders')
    ->setOptions(['timeout' => 15]);

$response = $this->requester->doRequest($request);
```

Or for every call made by a given requester, through its constructor — useful when you hand a pre-configured requester to a service:

```php
use WonderWp\Component\Http\WpRequester;

$slowApiRequester = new WpRequester(['timeout' => 15]);
```

The full list of options is in the [`WP_Http::request()` reference](https://developer.wordpress.org/reference/classes/wp_http/request/): `timeout`, `redirection`, `sslverify`, `reject_unsafe_urls`, `limit_response_size`, `user-agent`…

Without `WP_Http::request()` options of your own, everything uses the WordPress defaults, except `reject_unsafe_urls`, which the default requester turns on (see *Security considerations*).

The WordPress filter `http_request_args` still applies on top, to **every** HTTP call of the site, core and other plugins included — prefer per-request options above when you only mean to change one call.

## Security considerations

- **The default requester refuses internal and private addresses** (`localhost`, `127.0.0.1`, `10.x`, `192.168.x`, cloud metadata endpoints), on every redirect hop too. A call to one of them fails with a [network error](02_Reading_responses.md) ("L'URL fournie n'est pas valide."). For a trusted internal or development API, disable it for that call only:

  ```php
  $request = $this->requester
      ->createRequest('GET', 'http://db-admin.internal:8080/status')
      ->setOptions(['reject_unsafe_urls' => false]);
  ```

- **Never disable `reject_unsafe_urls` for a URL chosen by a visitor.** Checking the URL yourself first is not enough: a URL that passes validation can still redirect to an internal address, and every redirect hop is checked again only when `reject_unsafe_urls` stays on.
- **Keep `sslverify` on.** Turning it off lets anyone on the network read and change the exchange, tokens included.
- **Keep secrets out of URLs.** Send API keys in a header when the remote API allows it: URLs end up in server and proxy logs.
- **A header value or the method must not contain `\r`, `\n` or NUL.** The requester rejects one that does (a network error, nothing sent) rather than let a visitor-controlled value inject an extra header into the outgoing request.

## See also

- [Reading responses](02_Reading_responses.md) — what comes back
- [Overriding the requester](03_Overriding_the_requester.md) — fake requester for unit tests
- [Reference](90_Reference.md) — `RequesterInterface`, `Request`
- [Upgrading](99_Upgrading.md) — the `reject_unsafe_urls` default and the redirect behavior change
