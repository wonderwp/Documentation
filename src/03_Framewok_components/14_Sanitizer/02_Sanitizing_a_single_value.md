# Sanitizing a single value

This page lists the typed sanitizers of the package, the WordPress function behind each one, and which one to use for a value whose type you already know.

## The typed sanitizers

All of them are static methods of `WonderWp\Component\Sanitizer\Sanitizer`. Each one is a thin wrapper around a WordPress function: the package adds nothing but a name, except `sanitizeText()`.

| Method | Returns | WordPress function | What it does |
|---|---|---|---|
| `sanitizeText($data)` | `string` | `sanitize_text_field()` | strips tags, line breaks, tabs, extra spaces and percent-encoded characters. Does not HTML-encode the result |
| `sanitizeTextarea($data)` | `string` | `sanitize_textarea_field()` | like `sanitizeText()`, but keeps line breaks |
| `sanitizeHtml($data)` | `string` | `wp_kses_post()` | keeps the HTML allowed in post content, removes the rest (`<script>`, event attributes…) |
| `sanitizeEmail($data)` | `string` | `sanitize_email()` | removes the characters not allowed in an e-mail address; returns `''` if nothing valid is left |
| `sanitizeUrl($data)` | `string` | `sanitize_url()` | keeps `http`, `https`, `mailto`… URLs, returns `''` for `javascript:` and other unsafe schemes, adds `http://` to a URL without scheme (`example.com`). Does not HTML-encode `&` (storage context, unlike `esc_url()`'s display context) |
| `sanitizeInteger($data)` | `int` | `absint()` | casts to a **non-negative** integer: `'-5'` gives `5`, `'abc'` gives `0` |
| `sanitizeFloat($data)` | `float` | `floatval()` | casts to a float: `'3.14'` gives `3.14`, `'abc'` gives `0.0` |

The parameters are not typed: pass a string or a number. `sanitizeData($data)` is the automatic sanitizer described in [Sanitizing request data](01_Sanitizing_request_data.md).

## Example

```php
<?php

use WonderWp\Component\HttpFoundation\Request;
use WonderWp\Component\Sanitizer\Sanitizer;

$post = Request::getInstance()->request;

$title   = Sanitizer::sanitizeText((string) $post->get('title', ''));
$content = Sanitizer::sanitizeHtml((string) $post->get('content', ''));
$email   = Sanitizer::sanitizeEmail((string) $post->get('email', ''));
$page    = Sanitizer::sanitizeInteger($post->get('page', 1));
$rating  = Sanitizer::sanitizeFloat($post->get('rating', 0));
```

## Choosing the right one

- **Single-line text** (title, name, city): `sanitizeText()`. It no longer HTML-encodes, so the same method works whether the value will be printed in HTML, sent by e-mail, exported or returned by an API.
- **Several lines of text**: `sanitizeTextarea()`. `sanitizeText()` joins the lines.
- **Rich content from an editor**: `sanitizeHtml()`.
- **A count, an ID, a page number**: `sanitizeInteger()`. For a value that can be negative, use `intval()`.
- **A postcode, a phone number, a reference**: keep it as text, with `sanitizeText()`. A numeric sanitizer drops the leading zeros and the `+`.
- **A URL**, to print or to store: `sanitizeUrl()`. It no longer HTML-encodes either, so there is no separate "to store" variant any more — escape it yourself at render time, with `esc_url()`, as for any other value.
- **A value from a fixed list** (status, order, sort key): none of them. Check it against the list with `in_array($value, $allowed, true)`.

## Security considerations

- **Sanitize on input, escape on output.** These methods clean a value before you use or store it. None of them make it safe for every context: print it with `esc_html()`, `esc_attr()` or `esc_url()` according to the context, same as any other value — `sanitizeText()` and `sanitizeUrl()` no longer HTML-encode their result.
- **`sanitizeHtml()` does not depend on the user.** `wp_kses_post()` allows the tags of post content to everybody, whatever their `unfiltered_html` capability: links, images, tables, inline styles. Use it only for fields meant to hold HTML.
- **`sanitizeUrl()` returns `''` for unsafe schemes**: check for an empty result if the URL is required.
- **Sanitizing is not validating.** `sanitizeInteger('abc')` returns `0` and `sanitizeEmail('nope')` returns `''`, without any error. Validate the value when it matters, for instance with `is_email()` or the validator of [Forms](../05_Forms/index.md).

## See also

- [Sanitizing request data](01_Sanitizing_request_data.md) — the automatic sanitizer
- [Reference](90_Reference.md) — the public API
- [WordPress: sanitizing data](https://developer.wordpress.org/apis/security/sanitizing/) and [escaping data](https://developer.wordpress.org/apis/security/escaping/)
