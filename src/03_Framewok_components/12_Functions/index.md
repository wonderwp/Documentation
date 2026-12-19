# Functions

The `wonderwp/functions` package ships a handful of small, stateless helper functions that the framework itself relies on: merging and diffing arrays recursively, building an HTML attribute string, locating a plugin file with an optional theme override, redirecting, and telling an AJAX request from a normal one.
They are plain functions loaded once via Composer's `files` autoloader. There is no service to write and nothing to wire in your manager.

## When to use it

- You need one of these helpers in your own plugin or theme: `use function WonderWp\Functions\<name>;`, the same way the framework does internally.
- You build HTML attributes or include a file by name, and need to know exactly what the helper checks for you, and what it doesn't. See Security considerations in the guides below.
- To escape output for display, use WordPress's own `esc_html()` / `esc_attr()` / `esc_url()`. These helpers don't escape for you.

## Quick start

`composer require wonderwp/functions` (PHP ^8.3, WordPress 7)

```php
<?php

use function WonderWp\Functions\paramsToHtml;
use function WonderWp\Functions\array_merge_recursive_distinct;

$attrs = paramsToHtml(['class' => 'btn btn-primary', 'disabled' => null]);
// ' class="btn btn-primary" disabled'

$defaults  = ['theme' => ['colors' => ['primary' => 'blue']]];
$overrides = ['theme' => ['colors' => ['secondary' => 'red']]];
$config    = array_merge_recursive_distinct($defaults, $overrides);
// ['theme' => ['colors' => ['primary' => 'blue', 'secondary' => 'red']]]
```

That's all. Every function lives directly under `WonderWp\Functions` and is available as soon as the package is autoloaded.

## Key concepts

- **Array and string helpers** — merge, diff and filter arrays recursively, implode nested arrays. → [Array and string helpers](01_Array_and_string_helpers.md)
- **Building HTML attributes** — turn an array into an attribute string, with the value escaped for a double-quoted attribute and the attribute name validated. → [Building HTML attributes](02_Building_html_attributes.md)
- **Locating and including a plugin file** — resolve a file path with an optional theme override; refuses any `..` path segment. → [Locating and including plugin files](03_Locating_and_including_plugin_files.md)
- **Redirecting and detecting AJAX** — redirect a request, and tell whether a request was made via AJAX. → [Redirecting and detecting AJAX requests](04_Redirecting_and_detecting_ajax_requests.md)
- **Debugging** — dump a variable with file/line context, HTML-escaped. → [Debugging with trace](05_Debugging_with_trace.md)

## Configuration

No configuration: no container key, no manager service slot, no filter of its own. `redirect()`'s fallback branch applies WordPress's own `wp_redirect` filter, the same one `wp_redirect()` itself applies — see [Reference](90_Reference.md).

Full list of container keys, manager service slots and hooks: [Reference](90_Reference.md)

## Going further

- [Array and string helpers](01_Array_and_string_helpers.md) — `array_merge_recursive_distinct`, `array_diff_recursive`, `array_filter_recursive`, `implode_recursive`
- [Building HTML attributes](02_Building_html_attributes.md) — `paramsToHtml`, what it escapes and what it still doesn't
- [Locating and including plugin files](03_Locating_and_including_plugin_files.md) — `get_plugin_file`, `include_plugin_file`, and the path-traversal contract
- [Redirecting and detecting AJAX requests](04_Redirecting_and_detecting_ajax_requests.md) — `redirect`, `isAjax`, `sendAjaxVaryHeader`
- [Debugging with trace](05_Debugging_with_trace.md) — `trace()`
- [Reference](90_Reference.md) — container keys, service slots, hooks, public API
- [Upgrading](99_Upgrading.md) — breaking changes in this release

## See also

- [Forms](../05_Forms/index.md) — its view renderer builds attributes with `paramsToHtml()`
- [Sanitizer](../14_Sanitizer/index.md) — sanitizing and escaping values before they reach a view or a redirect
