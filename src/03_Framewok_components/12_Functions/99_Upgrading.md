# Upgrading

This release fixes three security findings and a handful of smaller bugs. There is no new major version of the package yet, and no symbol was removed — but several functions now behave differently for edge cases that used to pass through unsafely or silently.

## Breaking changes

**`paramsToHtml()` escapes the value and validates the attribute name (FN-001, Medium).** The value was only passed through `strip_tags()`; it is now also passed through `htmlspecialchars(…, ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8', false)` after that, and the attribute name is checked against the character set HTML5 allows in an attribute name.

- A value that relied on an unescaped `"` to inject a second attribute (`paramsToHtml(['class' => 'x" onmouseover="alert(1)"'])`) now renders as a single, literal-looking attribute instead. This was never a supported way to add two attributes — if you need two, pass two keys.
- A key that is not a valid HTML attribute name (contains whitespace, `"`, `'`, `>`, `/`, `=`, or a control character) is now silently dropped instead of being written raw.
- An already-escaped value (one that went through `esc_attr()` before being handed to `paramsToHtml()`) is **not** double-encoded: existing entities pass through unchanged.

See [Building HTML attributes](02_Building_html_attributes.md#security-considerations).

**`redirect()`'s script fallback is cleaned, but still accepts any host (FN-002, Medium).** When headers are already sent, the URL used to be written into an inline `<script>` tag completely unescaped — a `"` in it broke out of the string and ran arbitrary JavaScript. It is now cleaned the same way `wp_redirect()` already cleans its own branch (`wp_sanitize_redirect()`, `esc_url_raw()`) and JSON-encoded before being written. `redirect()` also now returns `bool` instead of `void` (`false` when nothing was written, for example a refused `javascript:` URL), and takes an optional `$status` parameter, matching `wp_redirect($url, $status)`.

`redirect()` still does **not** call `wp_safe_redirect()`: it accepts a redirect to any host, same as before. This was evaluated and intentionally not changed — see [Redirecting and detecting AJAX requests](04_Redirecting_and_detecting_ajax_requests.md#security-considerations) for why, and use `wp_safe_redirect()` / `wp_validate_redirect()` yourself where the destination must stay on this site.

**`get_plugin_file()` / `include_plugin_file()` refuse a `..` path segment (FN-003 / D1, Low).** `get_plugin_file()` now returns `''` — instead of a path that resolves outside the plugin — when `$filePath` contains a `..` path segment or a null byte; `include_plugin_file()` now returns `bool` instead of `void` (`false` when the path is refused or the resolved file doesn't exist, `true` once it has included it). A `$filePath` built from a trusted, hardcoded string (the normal case) is unaffected.

See [Locating and including plugin files](03_Locating_and_including_plugin_files.md#security-considerations).

**`array_merge_recursive_distinct()` no longer takes its arguments by reference (D3).** `array_merge_recursive_distinct(array $array1, array $array2)`, not `array &$array1, array &$array2`. The function never wrote back into either array, so this has no effect on an existing call with variables — it only means a literal array or an expression can now be passed directly, where it used to be a fatal `Error` ("could not be passed by reference").

## New, opt-in

- `sendAjaxVaryHeader(): bool` (FN-004) — sends `Vary: X-Requested-With`, for a template whose markup depends on `isAjax()` and sits behind a shared cache. `isAjax()` itself never calls it. See [Redirecting and detecting AJAX requests](04_Redirecting_and_detecting_ajax_requests.md).

## Other changes, not expected to affect any caller

- `trace()` no longer special-cases an ancestor function named `trace_modal()` (D4): that function doesn't exist anywhere in the framework or the Wonderful projects, so the branch never fired.
- `tests/bootstrap.php` now exits immediately outside the CLI SAPI (FN-005), so the Unit test suite can no longer be triggered over HTTP if `vendor/` is served by the web server.

## See also

- [Building HTML attributes](02_Building_html_attributes.md)
- [Locating and including plugin files](03_Locating_and_including_plugin_files.md)
- [Redirecting and detecting AJAX requests](04_Redirecting_and_detecting_ajax_requests.md)
- [Reference](90_Reference.md) — full public API
