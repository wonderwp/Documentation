# Reading responses

This page explains what the `WonderWp\Component\Http\Response` returned by the requester contains, including when the request fails.

## Status

| Method | True when the status is |
|---|---|
| `isInfo()` | 100–199 |
| `isOk()` | 200–299 |
| `isRedirect()` | 300–399 |
| `isClientError()` | 400–499 |
| `isServerError()` | 500–599 |
| `isError()` | 400–599 |

`getStatus()` returns the code itself, and `getMessage()` its label (`OK`, `Not Found`…).

The requester follows redirects itself, so you usually get the status of the final page — see [Making requests](01_Making_requests.md#redirects) for what a cross-origin redirect drops along the way, and `Response::getRedirectedTo()`. `isRedirect()` is true when redirects are not followed: for a `HEAD` request (not followed by default), when you set `redirection` to `0`, and for `304 Not Modified`. Beyond 5 redirects, the request fails (see *When the request fails* below).

## Headers

`getHeader()` is **case-insensitive**: ask for `Content-Type` or `content-type`, you get the same value, whatever case the server sent it in.

```php
$response->getHeader('Content-Type');          // 'application/json; charset=utf-8'
$response->getHeader('content-type');          // same value
$response->getHeader('x-ratelimit-remaining', '0');  // second argument: default value
```

A header sent several times (`set-cookie`, `link`…) comes back as an array of strings instead of a string. `getHeaders()` returns the whole array, with lower-case keys.

## Body

`getBody()` returns the body as a string, as received. Decode it yourself:

```php
if ($response->isOk()) {
    $data = json_decode((string) $response->getBody(), true, 512, JSON_THROW_ON_ERROR);
}
```

A `HEAD` request has an empty body.

## When the request fails

When no HTTP answer comes back (unknown host, timeout, refused connection, [refused URL](01_Making_requests.md)), the requester does not throw. It returns a `Response` with:

- `getStatus()`: `500`, so `isOk()` is false and `isServerError()` and `isError()` are true;
- `getMessage()`: the WordPress error message, for example `cURL error 28: Operation timed out…`;
- `getBody()`: `null`;
- `isNetworkError()`: `true`;
- `getError()`: the `WP_Error`, or `null` when there was no network error.

A network failure and a real `500` from the remote server therefore have the same status. Tell them apart with `isNetworkError()`, not the body:

```php
if ($response->isNetworkError()) {
    // Nothing was received: network error, timeout, refused URL…
    error_log('Catalogue unreachable: ' . $response->getError()->get_error_message());
} elseif ($response->isServerError()) {
    // The remote server answered with a 5xx
}
```

`getBody()` is always a string or `null` (never a `WP_Error`): `json_decode((string) $response->getBody(), true)` is safe to call even after a network error — it returns `null`.

## Security considerations

- **The body comes from another server: treat it as user input.** Escape it before display (`esc_html()`, `esc_attr()`, `wp_kses_post()`), validate the decoded data before saving it, and never pass it to `eval()`, `unserialize()` or a SQL query.
- **Do not show `getMessage()` to visitors** after a network error: it can reveal internal host names, addresses or ports. Log it, and display a generic message.
- **Do not log the raw URL** if it can carry a secret in its query string (an API key, for example): log `strtok($url, '?')` instead, and put secrets in a header rather than the query string when the remote API allows it.

## See also

- [Making requests](01_Making_requests.md) — redirects, timeout and refused URLs
- [Reference](90_Reference.md) — the `Response` class
- [Upgrading](99_Upgrading.md) — the body change on a network error
