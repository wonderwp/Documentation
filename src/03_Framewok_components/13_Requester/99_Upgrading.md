# Upgrading

This release breaks a few things on purpose, to make the default requester safe and its errors predictable. There is no "old → new" class or method rename: every item below is a behavior change.

## Internal and private addresses are now refused by default

`wwp.http.requester` now calls `WP_Http::request()` with `reject_unsafe_urls => true`. A call to `localhost`, `127.0.0.1`, a Docker service name, an intranet host, or a port outside `80`/`443`/`8080` now fails — including through a redirect — where it used to succeed.

The error is the WordPress message for a refused URL ("L'URL fournie n'est pas valide."), as a [network error](02_Reading_responses.md): `getStatus()` is `500` and `isNetworkError()` is `true`.

**Migration.** For a specific call to a trusted internal or development API, disable the check on that request only:

```php
$request = $this->requester
    ->createRequest('GET', 'http://wordpress:80/wp-json')
    ->setOptions(['reject_unsafe_urls' => false]);

$response = $this->requester->doRequest($request);
```

There is no separate "unsafe" service to switch to: the default itself is now the safe one, and `setOptions()` is the per-call escape hatch. Never disable `reject_unsafe_urls` for a URL influenced by a visitor — see [Making requests](01_Making_requests.md#security-considerations).

## Redirects no longer carry your headers or body to another origin

The requester now follows redirects itself instead of leaving it to `WP_Http`. A redirect to the **same origin** (scheme, host and port) still keeps your headers and body, exactly as before. A redirect to **another origin** now gets neither: the method is forced to `GET`, and `Authorization`, API keys, cookies and the request body stay with you.

**Who this affects.** Only calls that are redirected to a different host, scheme or port than the one you called, and that relied on the dropped headers to answer (most commonly: authentication required again at the redirect target). A redirect used only to serve a file (a CDN, a storage bucket) is unaffected in practice, since those rarely require your original `Authorization`.

**Migration.** If a call that used to succeed now returns a `401`/`403` from the redirect target, or a `200` with unexpected content, check `Response::getRedirectedTo()`: it holds the cross-origin destination that was followed, or `null` if none was.

```php
$response = $this->requester->get('https://api.example.com/v2/documents/42', ['Authorization' => 'Bearer ' . $token]);

if (null !== $response->getRedirectedTo()) {
    // The call ended up at $response->getRedirectedTo(), without the Authorization header.
    // Call that URL directly, with the credentials it expects, if it still needs authentication.
}
```

## A network failure no longer puts the `WP_Error` in the body

When no HTTP answer came back (DNS failure, timeout, refused URL…), `getBody()` used to return the `WP_Error` object instead of a string. `(string) $response->getBody()` or `json_decode($response->getBody())` then threw a `TypeError`.

`getBody()` now returns `null` in that case. `getStatus()` still reports `500`, so existing `isError()`/`isServerError()` checks keep working unchanged.

**Migration.** Replace a `getBody() instanceof \WP_Error` check with `isNetworkError()`, and read the error with `getError()`:

```php
// Before
$body = $response->getBody();
if ($body instanceof \WP_Error) {
    error_log($body->get_error_message());
}

// After
if ($response->isNetworkError()) {
    error_log($response->getError()->get_error_message());
}
```

Code that already only tested `isError()`/`getStatus()` needs no change.

## A custom requester must now declare native PHP types

`RequesterInterface`, and `AbstractRequester` with it, now declare native parameter and return types on every method: `createRequest(string $method, string $uri, array $headers = [], string|array|null $body = null): Request`, `doRequest(Request $request): Response`, and the six verbs `(string $uri, array $headers = [], string|array|null $body = null): Response`.

**Migration.** A class that implements `RequesterInterface` (directly, or by extending `AbstractRequester`) with untyped parameters, or types incompatible with the ones above, fails to load with a fatal error ("Declaration must be compatible…"). Add the same types to your class. See [Overriding the requester](03_Overriding_the_requester.md) and [Reference](90_Reference.md).

## See also

- [Making requests](01_Making_requests.md) — options, redirects, security
- [Reading responses](02_Reading_responses.md) — `isNetworkError()`, `getError()`, `getRedirectedTo()`
- [Overriding the requester](03_Overriding_the_requester.md) — writing a requester with the new types
