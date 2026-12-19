# Reading request data

This page shows how to get the shared request and read the URL parameters, form fields, cookies, headers and uploaded files of the current HTTP request.

## Getting the request

| Where you are | What you write |
|---|---|
| A front-end controller (`AbstractPluginFrontendController`) | `$this->request` |
| A plugin manager (`AbstractManager`), after `run()` | `$this->request` |
| An admin-ajax action of an API service | `$this->request`, or `$this->requestParameter('field')` for the POST body. See [API](../10_Ajax/02_Declaring_admin_ajax_actions.md) |
| Anywhere else: a service, a view, a hook callback | `\WonderWp\Component\HttpFoundation\Request::getInstance()` |

All of them are **the same object**. It is built from the PHP globals (`$_GET`, `$_POST`, `$_COOKIE`, `$_FILES`, `$_SERVER`) the first time `Request::getInstance()` is called, then reused until the end of the HTTP request. In a WonderWp site, that first call is made by the first plugin manager that runs, when its plugin file is loaded.

Consequences:

- changes made to `$_GET` or `$_POST` after that moment are not seen by the request;
- changes made to the request are seen by every reader. The [router](../03_Routing/index.md), for example, adds the placeholders of the matched route (`{slug}`…) to `$request->query`.

In a REST endpoint, use the `WP_REST_Request` that WordPress passes to your callback, not this object.

## Parameter bags

The request is a [Symfony `Request`](https://symfony.com/doc/7.4/components/http_foundation.html#accessing-request-data). Each source of data is a public property, called a bag:

| Bag | Contains | Replaces |
|---|---|---|
| `$request->query` | URL parameters (`?term=dune`) | `$_GET` |
| `$request->request` | Fields of a POST form, or of a PUT / PATCH / DELETE body | `$_POST` |
| `$request->cookies` | Cookies | `$_COOKIE` |
| `$request->files` | Uploaded files, as `Symfony\Component\HttpFoundation\File\UploadedFile` | `$_FILES` |
| `$request->headers` | HTTP headers, case-insensitive (`$request->headers->get('accept-language')`) | `$_SERVER['HTTP_*']` |
| `$request->server` | Server variables | `$_SERVER` |
| `$request->attributes` | Values set by code during the request. Empty by default | — |

```php
<?php

use Symfony\Component\HttpFoundation\Exception\BadRequestException;
use WonderWp\Component\HttpFoundation\Request;

$request = Request::getInstance();

$term    = $request->query->getString('term');      // '' when missing
$tags    = $request->query->all('tags');            // ?tags[]=a&tags[]=b → ['a', 'b']
$hasPage = $request->query->has('page');
$email   = $request->request->getString('email');   // POST field

try {
    $page = $request->query->getInt('page', 1);     // 1 when missing
} catch (BadRequestException $e) {
    $page = 1;                                      // ?page=abc or ?page[]=1
}
```

Typed getters on every bag: `getString()`, `getInt()`, `getBoolean()`, `getAlpha()`, `getAlnum()`, `getDigits()`, `getEnum()`, plus `get()`, `all()`, `has()`, `keys()`. Use `all('key')` to read an array.

`$request->get('key')`, which searches `attributes`, then `query`, then `request`, is **deprecated** since Symfony 7.4 and removed in Symfony 8. Name the bag instead.

## Malformed values

The bags reject values that do not have the expected shape, with a `Symfony\Component\HttpFoundation\Exception\BadRequestException`:

- `getInt('page')` with `?page=abc`;
- `get('term')`, `getString('term')` and the other scalar getters with `?term[]=x` (an array);
- `all('tags')` with `?tags=x` (a string).

Nothing in WordPress catches this exception: uncaught, it ends the page with the WordPress "critical error" screen (HTTP 500). Anyone can type such a URL, so catch it around the getters that read visitor input, as in the example above.

## Slashes

WordPress adds backslashes to `$_GET`, `$_POST` and `$_COOKIE` (`wp_magic_quotes()`, right after `plugins_loaded`). Whatever the moment the shared request is first built, its values are always **as sent** (`O'Brien`), never with the backslashes WordPress adds. Do not call `wp_unslash()` or `stripslashes()` on them: you would remove backslashes that the visitor really typed.

## The current URL and method

| Method | Returns |
|---|---|
| `getMethod()`, `isMethod('POST')` | The HTTP method. Honours the `X-HTTP-Method-Override` header on a POST request |
| `getPathInfo()` | The path, without the query string: `/books/` |
| `getUri()` | The full URL, query string included |
| `getQueryString()` | The normalized query string, or `null` |
| `isXmlHttpRequest()` | `true` when the `X-Requested-With: XMLHttpRequest` header is sent |
| `isSecure()` | `true` over HTTPS |

## Security considerations

- **Values are raw.** The request neither sanitizes nor escapes anything. Sanitize on input (`sanitize_text_field()`, `absint()`, `sanitize_email()`…) and escape on output (`esc_html()`, `esc_attr()`, `esc_url()`).
- **No permission check.** Reading the request does not verify who sends it. Before changing data, check a nonce (`check_admin_referer()`, `wp_verify_nonce()`) and a capability (`current_user_can()`).
- **Catch `BadRequestException`** around the getters that read visitor input (see above), or a crafted URL shows the "critical error" page.
- **Host and client IP come from the visitor.** No trusted proxies or hosts are configured: `getHost()`, `getUri()` and `getSchemeAndHttpHost()` use the `Host` header sent by the client, and `getClientIp()` returns `REMOTE_ADDR` (the proxy's address behind a reverse proxy). Build links, redirects and e-mails with `home_url()`, not with these methods.
- **Uploaded files.** `getClientOriginalName()` and `getClientMimeType()` are chosen by the visitor. Move files with `wp_handle_upload()` and check their type with `wp_check_filetype_and_ext()`.

## See also

- [Using the session](02_Using_the_session.md) — the session attached to this request
- [Declaring admin-ajax actions](../10_Ajax/02_Declaring_admin_ajax_actions.md) — `requestParameter()` in API services
- [Symfony: accessing request data](https://symfony.com/doc/7.4/components/http_foundation.html#accessing-request-data)
