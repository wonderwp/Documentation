# Overriding the requester

This page explains how to write your own requester, to replace the default one for the whole site or to fake HTTP calls in your unit tests.

## When do you need this?

Rarely. Most plugins use the requester of the container as it is, and set timeouts or SSL options with the [WordPress filters](01_Making_requests.md). Write your own requester when:

- you test a service that calls a remote API, and want unit tests that run without network or WordPress;
- the whole site must go through another HTTP client (Guzzle, a client with retries or a cache…).

## Writing a requester

Extend `WonderWp\Component\Http\AbstractRequester` and implement `doRequest()`. The abstract class already provides `createRequest()` and the six verb methods, which all end up in `doRequest()`:

```php
<?php

namespace MyVendor\Plugin\Library\Tests\Unit;

use WonderWp\Component\Http\AbstractRequester;
use WonderWp\Component\Http\Request;
use WonderWp\Component\Http\Response;

class FakeRequester extends AbstractRequester
{
    /** @var Request[] */
    public array $sent = [];

    public function __construct(private Response $response)
    {
    }

    public function doRequest(Request $request): Response
    {
        $this->sent[] = $request;

        return $this->response;
    }
}
```

To implement `WonderWp\Component\Http\RequesterInterface` directly, without the abstract class, you must write its eight methods: `createRequest()`, `doRequest()` and the six verbs, with the same native parameter and return types as the interface (see [Reference](90_Reference.md)).

Return the same kind of `Response` as the default requester: `getHeader()` is case-insensitive, and a network failure is a status `500` with `getBody()` at `null` and `isNetworkError()` at `true` — never the error object as the body. Your callers then behave the same with both. See [Reading responses](02_Reading_responses.md).

## Faking HTTP in a unit test

Hand the fake to the service you test, in place of `$container['wwp.http.requester']`:

```php
$requester = new FakeRequester(new Response(200, 'OK', ['content-type' => 'application/json'], '{"title":"Dune"}'));
$client    = new BookCatalogClient($requester);

$this->assertSame('Dune', $client->findByIsbn('9780441013593')['title']);
$this->assertSame('GET', $requester->sent[0]->getMethod());
```

The `Response` constructor takes, in this order: the status, the message, the headers, the body, then an optional `\WP_Error` (for a network error) and an optional redirect destination. To simulate a network error, pass the `WP_Error` as the fifth argument rather than as the body: `new Response(500, 'cURL error 28: …', [], null, new \WP_Error('http_request_failed', 'cURL error 28: …'))`.

Mocking at the WordPress level, with the `pre_http_request` filter, also works in integration tests. Unlike before, the `headers` entry of the array you return can be either a plain PHP array or a `WpOrg\Requests\Utility\CaseInsensitiveDictionary`, as WordPress itself returns: the default requester accepts both.

## Replacing the default requester for the whole site

Redefine the container key from your own code, before anything reads it, for example in your plugin's bootstrap file:

```php
use WonderWp\Component\DependencyInjection\Container;

Container::getInstance()['wwp.http.requester'] = fn () => new \MyVendor\Http\GuzzleRequester();
```

The framework itself does not read this key: only the services that receive it are affected, and they all get your requester. Once a service has read the key, the container refuses any new definition (`Pimple\Exception\FrozenServiceException`): define yours early.

## See also

- [Making requests](01_Making_requests.md) — request options through the WordPress filters
- [Dependency Injection](../01_Dependency_Injection/index.md) — how container keys are redefined
- [Reference](90_Reference.md) — `RequesterInterface`, `AbstractRequester`
- [Upgrading](99_Upgrading.md) — the native types a custom requester must now match
