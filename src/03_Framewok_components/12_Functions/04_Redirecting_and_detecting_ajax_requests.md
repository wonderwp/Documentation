# Redirecting and detecting AJAX requests

Two small helpers for request handling: sending a redirect regardless of whether headers were already sent, and telling whether the current request was made via AJAX.

## `redirect()`

```php
<?php

use function WonderWp\Functions\redirect;

redirect('/thank-you/');
```

If headers have not been sent yet, it calls WordPress's `wp_redirect($url, $status)` and returns its result. If they have (output already started — always true in a WonderWp admin screen, whose controller callback runs after `admin-header.php`, and likely true in a shortcode rendered inside `the_content`), it falls back to an inline `<script>window.location.href = …;</script>` tag that redirects from the browser, and returns `true`; it returns `false` instead, without writing anything, when the cleaned-up URL turns out empty (see below).

Neither branch stops execution: `redirect()` does not call `exit`. Call `exit;` yourself right after it if the rest of the request should not run.

### Security considerations

**What it protects against.** Both branches now apply the same cleaning WordPress gives `wp_redirect()`: the `"wp_redirect"` filter, then `wp_sanitize_redirect()` (strips characters not valid in a URL/header value), then `esc_url_raw()` (drops schemes WordPress doesn't allow, such as `javascript:` or `data:`). The fallback script writes the result through `wp_json_encode()` with `JSON_HEX_TAG | JSON_HEX_AMP | JSON_HEX_APOS | JSON_HEX_QUOT`, so a value cannot close the `<script>` tag or break out of the JS string literal (**this closes FN-002**, the script-injection finding: `redirect('"; alert(document.cookie); //')` before this fix produced executable script in the page; it now renders a plain, inert URL string).

**What it does not protect against — kept on purpose:**

- **Open redirect.** `redirect()` still calls `wp_redirect()`, not `wp_safe_redirect()`. `wp_safe_redirect()` would force the redirect back to the site's home URL unless the target host is on the `allowed_redirect_hosts` filter list. This package does **not** switch to it: at least one real caller (the "game redirections" plugin used by several Wonderful projects) lets an admin configure a destination URL on a different domain by design, with no `allowed_redirect_hosts` entry declared anywhere — switching would silently break that feature instead of closing a vulnerability nobody is exposed to through it. If *your* `$url` can be influenced by a request parameter and must stay on this site, call `wp_safe_redirect()` or `wp_validate_redirect()` yourself instead of `redirect()`.

**Your contract:** `redirect()` now cleans the URL for you on both branches, but it still accepts any host. If `$url` can be influenced by a request parameter (`$_GET['redirect_to']` and the like) and the destination must stay on this site, use `wp_safe_redirect()` / `wp_validate_redirect()` instead.

## `isAjax()`

```php
<?php

use function WonderWp\Functions\isAjax;

if (isAjax()) {
    // branch the response for an AJAX call
}
```

Returns `true` when the `X-Requested-With` request header equals `xmlhttprequest` (case-insensitively), or when a `forceajax` query parameter is present — whichever request library sets that header.

This is a **detection** helper, not an access or trust boundary: both signals (`X-Requested-With` and `?forceajax`) are set by the client and are trivial to forge. Use it to pick a response format (JSON vs. HTML), never as an authentication, authorization or CSRF check. It is unrelated to WordPress's own `wp_doing_ajax()` (which detects an `admin-ajax.php` request).

**Shared-cache consideration.** If a template renders different markup depending on `isAjax()` (a common pattern: skip the header/footer for an ajax-loaded fragment), a shared cache that keys its entry on the URL alone — a CDN in "cache everything" mode, a default Varnish setup — can serve that partial page to every visitor of the same URL once it has cached one request with the `X-Requested-With` header or `?forceajax` set. `isAjax()` itself does not call `sendAjaxVaryHeader()` for you (not every page that checks it sits behind such a cache), so call it yourself, before any output, from a template whose markup depends on `isAjax()`:

```php
<?php

use function WonderWp\Functions\isAjax;
use function WonderWp\Functions\sendAjaxVaryHeader;

if (isAjax()) {
    sendAjaxVaryHeader(); // Vary: X-Requested-With
    // render the fragment only
}
```

`sendAjaxVaryHeader()` returns `false` without sending anything if headers were already sent (too late to add a header at that point), `true` otherwise.

## See also

- [Locating and including plugin files](03_Locating_and_including_plugin_files.md)
- [Reference](90_Reference.md) — full public API
