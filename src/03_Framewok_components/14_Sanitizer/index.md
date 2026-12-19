# Sanitizer

The `wonderwp/sanitizer` package cleans untrusted input with the WordPress sanitization functions: pass it a whole array of request values, and it picks a sanitizer for each value from what the value looks like.
The sanitizer is ready in the container: there is nothing to register and nothing to configure.

## When to use it

- You read posted fields, query parameters or a decoded JSON body, and want to strip tags and normalize the values before you use or store them.
- You want a short, consistent name for a WordPress sanitizer (`Sanitizer::sanitizeEmail()`, `Sanitizer::sanitizeHtml()`…) on a single value whose type you know.
- Sanitizing is not escaping: still escape every value when you print it (`esc_html()`, `esc_attr()`, `esc_url()`).
- To check that values are valid (required, format, length), use the validator of [Forms](../05_Forms/index.md): the sanitizer never rejects a value.

## Quick start

`composer require wonderwp/sanitizer` (PHP ^8.3, WordPress 7)

In a controller action or a hook callback that handles a form submission:

```php
<?php

use WonderWp\Component\HttpFoundation\Request;
use WonderWp\Component\Sanitizer\Sanitizer;

$posted = Request::getInstance()->request->all();
$clean  = Sanitizer::getInstance()->sanitize($posted);

// $posted: ['name' => '<b>Ada</b>', 'age' => '36', 'email' => 'ada@example.com', 'tags' => ['<i>php</i>']]
// $clean:  ['name' => 'Ada',        'age' => 36,   'email' => 'ada@example.com', 'tags' => ['php']]
```

That's all. Each value, at any depth, goes through the WordPress function that matches its shape: numbers are cast, e-mails go through `sanitize_email()`, URLs through `sanitize_url()`, and other strings lose their tags.

## Key concepts

- **Automatic sanitization** — `sanitize()` (or the static `sanitizeData()`) walks an array and guesses a type for each value. Read its rules before you rely on it: a number only converts when nothing would be lost (sign and leading zeros are kept otherwise), and nothing is HTML-encoded — sanitizing is not escaping. → [Sanitizing request data](01_Sanitizing_request_data.md)
- **Typed sanitizers** — one static method per type, each a thin wrapper around a WordPress function, for the values whose type you already know. → [Sanitizing a single value](02_Sanitizing_a_single_value.md)
- **Shared instance** — `Sanitizer::getInstance()` and the container key `wwp.sanitizer` return the same object. → [Reference](90_Reference.md)

## Configuration

No configuration. The rules are fixed; to treat a field differently, call the typed sanitizer you need on that field. → [Sanitizing a single value](02_Sanitizing_a_single_value.md)

Full list of container keys, manager service slots and hooks: [Reference](90_Reference.md)

## Going further

- [Sanitizing request data](01_Sanitizing_request_data.md) — how `sanitize()` picks a sanitizer, what it changes in your data, when not to use it
- [Sanitizing a single value](02_Sanitizing_a_single_value.md) — the typed sanitizers and the WordPress functions behind them
- [Reference](90_Reference.md) — container keys, hooks, public API
- [Upgrading](99_Upgrading.md) — decimal strings now become floats, `sanitizeText()`/`sanitizeUrl()` no longer HTML-encode, the container key now comes from the package

## See also

- [Http Foundation](../04_Http_Foundation/index.md) — the `Request` you read the values from
- [Forms](../05_Forms/index.md) — validating submitted data
- [Dependency Injection](../01_Dependency_Injection/index.md) — the container that holds `wwp.sanitizer`
- [WordPress: sanitizing data](https://developer.wordpress.org/apis/security/sanitizing/) — the functions the package wraps
