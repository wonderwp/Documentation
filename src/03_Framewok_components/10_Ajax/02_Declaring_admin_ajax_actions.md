# Declaring admin-ajax actions

This page shows how to turn a method of your API service into an `admin-ajax.php` action with the `#[WPAjaxEndpoint]` attribute, and how to write it safely.

For new code, prefer [REST endpoints](01_Declaring_REST_endpoints.md): WordPress validates their arguments and checks their permissions for you.

## Opt-in, closed by default

A method becomes an admin-ajax action only if you add `#[WPAjaxEndpoint]` to it. A method with neither `#[WPApiEndpoint]` nor `#[WPAjaxEndpoint]` is **not exposed anywhere**, not even to logged-in users — not a helper, not a REST permission/validation callback, not an inherited method of `AbstractApiService` or `AbstractService`.

| Argument of `WPAjaxEndpoint` | Default | Role |
|---|---|---|
| `public` | `false` | Also hooked on `wp_ajax_nopriv_<ClassName>.<method>`: reachable by logged-out visitors. |
| `nonce` | `true` | `true`: nonce action `<ClassName>.<method>`, read from `_ajax_nonce` or `_wpnonce`. A string: a custom nonce action. `false`: no nonce check — an explicit opt-out, e.g. for a public page behind a full-page cache. |
| `capability` | `null` | Checked with `current_user_can()` before the method runs. `null`: no capability check. |

The framework checks the nonce, then the capability, **before** calling your method, and ends the request with a 403 if either fails.

`<ClassName>` is the short class name, without namespace: `LibraryApiService`. Two plugins whose API services have the same short name share the same actions.

## Writing an action

```php
<?php

namespace MyVendor\Plugin\Library\Service;

use WonderWp\Component\API\AbstractApiService;
use WonderWp\Component\API\Annotation\WPAjaxEndpoint;
use WonderWp\Component\HttpFoundation\Result;

class LibraryApiService extends AbstractApiService
{
    // logged-in users only, nonce "LibraryApiService.searchBooks" required (the default)
    #[WPAjaxEndpoint]
    public function searchBooks(): void
    {
        $term   = sanitize_text_field((string) $this->requestParameter('term'));
        $titles = wp_list_pluck(get_posts(['post_type' => 'book', 's' => $term]), 'post_title');

        $this->respond(new Result(200, ['titles' => $titles]));
    }

    // reachable by anonymous visitors too, no nonce (behind a page cache, say)
    #[WPAjaxEndpoint(public: true, nonce: false)]
    public function popularBooks(): void
    {
        $this->respond(new Result(200, ['titles' => $this->topBookTitles()]));
    }

    // logged-in users, nonce checked, and a capability check on top
    #[WPAjaxEndpoint(capability: 'manage_options')]
    public function purgeCache(): void
    {
        // ...
        $this->respond(new Result(200));
    }

    private function topBookTitles(): array
    {
        return wp_list_pluck(get_posts(['post_type' => 'book', 'orderby' => 'comment_count']), 'post_title');
    }
}
```

What happens on a call:

1. the framework checks the nonce (unless `nonce: false`), then the `capability` (if set) — on failure, `wp_die(-1, 403)` and your method is never called;
2. it stores the current `WonderWp\Component\HttpFoundation\Request` in `$this->request`;
3. it calls your method without arguments. Its return value is ignored: write the answer yourself;
4. it calls `wp_die()` to end the request.

## Reading the request

- `$this->requestParameter('term')` returns one field of the **POST body**, or `null`.
- `$this->requestParameter()` returns all the POST fields as an array.
- For the query string, use `$this->request->query->get('term')` (a Symfony `ParameterBag`).

Values are returned as sent: nothing is sanitized. `$this->request` is only set for admin-ajax actions: in a REST handler, use the `WP_REST_Request` instead — calling `requestParameter()` there fails, since no ajax request ever reached the service.

## Answering

`$this->respond(Result $result, string $format = 'json')` sends the `Result`'s own code as the real HTTP status (`status_header()`), and — with `format: 'json'` — a `Content-Type: application/json; charset=…` header (if headers are not sent yet) and the result as `wp_json_encode($result->jsonSerialize(), …)`, HTML-escaped (`JSON_HEX_*`) so a value that ends up rendered as HTML can't execute. With any other format, it sends the status but echoes nothing. It returns the `Result`.

## Calling the action from JavaScript

`ajaxurl` only exists in the admin. On the front end, pass the URL and a nonce to your script, from your asset service for instance:

```php
wp_add_inline_script('library', 'const libraryAjax = ' . wp_json_encode([
    'url'   => admin_url('admin-ajax.php'),
    'nonce' => wp_create_nonce('LibraryApiService.searchBooks'),
]), 'before');
```

Then post the action name, the nonce and your fields:

```js
const body = new FormData();
body.append('action', 'LibraryApiService.searchBooks');
body.append('_ajax_nonce', libraryAjax.nonce);
body.append('term', 'dune');
const { data } = await (await fetch(libraryAjax.url, { method: 'POST', body })).json();
```

## Security considerations

The framework checks a nonce and an optional capability for you, but still nothing else. In each action, you must:

- **sanitize and validate every parameter** (`sanitize_text_field()`, `absint()`, an allowlist of values…) before using it in a query, a path or an output — the nonce and capability checks say nothing about the shape of your data;
- **escape** what the client will render as HTML;
- **think twice before `public: true`**: the nonce for a `public` action is shared by every visitor and valid for 12 to 24 hours — fine for a read-only, low-value action, not for one with a side effect;
- **keep `private` what should not be callable at all** — only a `public`, non-static method carrying `#[WPAjaxEndpoint]` is ever reachable from `admin-ajax.php`.

To expose only a chosen subset of methods a different way, see [Overriding endpoint registration](04_Overriding_endpoint_registration.md).

## See also

- [Declaring REST endpoints](01_Declaring_REST_endpoints.md) — the recommended alternative
- [Http Foundation](../04_Http_Foundation/index.md) — `Request` and `Result`
- [WordPress AJAX handbook](https://developer.wordpress.org/plugins/javascript/ajax/) — nonces and `admin-ajax.php`
- [Reference](90_Reference.md) — the `wp_ajax_*` hooks and the `WPAjaxEndpoint` attribute
