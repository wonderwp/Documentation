# Sanitizing request data

This page shows how `sanitize()` cleans a whole array of untrusted values, what it changes in your data, and when to sanitize field by field instead.

## Sanitizing an array

Get the sanitizer, then pass it the values to clean: a whole parameter bag, one field, or a decoded JSON body.

```php
<?php

use WonderWp\Component\HttpFoundation\Request;
use WonderWp\Component\Sanitizer\Sanitizer;

$sanitizer = Sanitizer::getInstance();

$filters = $sanitizer->sanitize(Request::getInstance()->query->all());
$comment = $sanitizer->sanitize((string) Request::getInstance()->request->get('comment', ''));
```

- `$sanitizer->sanitize($data)` and `Sanitizer::sanitizeData($data)` do the same thing. Use the static form when you have no instance at hand.
- With access to the container, `$container['wwp.sanitizer']` returns the same object as `Sanitizer::getInstance()`.
- Arrays are walked at any depth: both values and string keys are sanitized (a key dropped to an empty string is removed).

## How a sanitizer is picked

Each value goes through the first rule that matches:

| # | The value is… | It goes through | Result |
|---|---|---|---|
| 1 | an array | `sanitizeData()` on each item, and its string keys through `sanitizeText()` | an array, keys cleaned too |
| 2 | `null`, a `bool`, or an object | nothing | returned as is |
| 3 | a native PHP `int` or `float` | nothing | returned as is, sign included |
| 4 | a string written as a canonical integer (no leading zero, no `+`, no exponent) | `filter_var(…, FILTER_VALIDATE_INT)` | an `int`, sign kept — unless out of range, then kept as text |
| 5 | a string written as a canonical decimal (same rule, applied after the point) | cast to `float` | a `float`, sign kept |
| 6 | an e-mail address (`is_email()`) | `sanitizeEmail()` (`sanitize_email()`) | a `string` |
| 7 | an absolute `http://` or `https://` URL (`filter_var(…, FILTER_VALIDATE_URL)`) | `sanitizeUrl()` (`sanitize_url()`) | a `string` |
| 8 | any other string | `sanitizeText()` (`sanitize_text_field()`) | a `string`, tags stripped |

`sanitizeText()` runs only `sanitize_text_field()`: it strips tags, line breaks, tabs, extra spaces and percent-encoded characters (`%3D`). It does **not** HTML-encode the result — sanitizing is not escaping, see [Security considerations](#security-considerations).

## What it does to your data

The rules are guesses based on the shape of the value, not on what the field means. Check these cases against your fields:

| Input | Output | Why |
|---|---|---|
| `'36'` | `36` | canonical integer |
| `'48.8566'` | `48.8566` | canonical decimal |
| `'-5'`, `-5` | `-5` | the sign is kept |
| `'01234'` (postcode) | `'01234'` | a leading zero is not canonical: kept as text, untouched |
| `'0612345678'`, `'+33612345678'` (phone) | `'0612345678'`, `'+33612345678'` | a leading `0` or `+` is not canonical: kept as text |
| `'06 12 34 56 78'` | `'06 12 34 56 78'` | not numeric (spaces): kept as text |
| `'1e3'` | `'1e3'` | exponent notation is not canonical: kept as text |
| `'99999999999999999999'` | `'99999999999999999999'` | out of `int` range: kept as text instead of being silently truncated |
| `'Tom & Jerry'` | `'Tom & Jerry'` | not HTML-encoded any more |
| `"O'Brien"` | `"O'Brien"` | same |
| `'3 < 5'` | `'3 &lt; 5'` | `sanitize_text_field()`'s own handling of a lone `<` that doesn't open a tag — not doubled any more |
| `"line 1\nline 2"` | `'line 1 line 2'` | line breaks are removed; use `sanitizeTextarea()` to keep them |
| `'<p>Hello <strong>world</strong></p>'` | `'Hello world'` | all tags are stripped, even harmless ones |
| `'https://example.com/path'` | `'https://example.com/path'` | recognized as a URL |
| `'https://example.com/?a=1&b=2'` | `'https://example.com/?a=1&b=2'` | a query string **is** recognized as a URL now, and kept exactly: `sanitize_url()` does not encode `&` |
| `'report.pdf'`, `'example.com'` | `'report.pdf'`, `'example.com'` | no scheme: no longer taken for a domain, kept as text |
| `'"><img src=x onerror=alert(1)>'` (as an array key) | `'">'` | tags are stripped from keys too; a character outside a tag (here a stray `"` and `>`) is not itself dangerous and is left as is — escape it at render time like any other value |

A string is only converted to a number when nothing would be lost by the round trip (no sign, no leading zero, no `+`, no exponent dropped) — see [Upgrading](99_Upgrading.md) if you relied on the old, lossy behaviour.

An absolute URL is now any string starting with `http://` or `https://` that `filter_var(…, FILTER_VALIDATE_URL)` accepts, checked and validated in linear time. Earlier versions used a regular expression that could take about a millisecond of CPU per value (worse on a large form) and guessed at `name.ext`-shaped text, which is no longer the case.

## When to sanitize field by field

`sanitize()` suits flat forms of short, single-line text fields. Sanitize field by field, with the [typed sanitizers](02_Sanitizing_a_single_value.md), when a field:

- must keep a non-canonical numeric form (a postcode with a leading zero, `+33…`, a reference number): `sanitize()` already keeps these as text, but say so explicitly with `Sanitizer::sanitizeText()` if you don't want the canonical cases (`'36'`, `'-5'`) converted either;
- holds several lines: `Sanitizer::sanitizeTextarea()` — `sanitize()` always collapses line breaks;
- holds rich HTML from an editor: `Sanitizer::sanitizeHtml()`.

You can mix both: run `sanitize()` on the whole array, then overwrite the fields that need another treatment with a sanitizer applied to the **raw** value.

```php
<?php

use WonderWp\Component\HttpFoundation\Request;
use WonderWp\Component\Sanitizer\Sanitizer;

$raw   = Request::getInstance()->request->all();
$clean = Sanitizer::sanitizeData($raw);

$clean['postcode'] = Sanitizer::sanitizeText((string) ($raw['postcode'] ?? ''));
$clean['message']  = Sanitizer::sanitizeTextarea((string) ($raw['message'] ?? ''));
```

## Security considerations

- **Escape on output, always.** None of the rules HTML-encode any more — sanitizing is not escaping. Print every value with `esc_html()`, `esc_attr()` or `esc_url()` according to the context, text included.
- **A sanitized value is not a safe URL.** A string such as `javascript:alert(1)` does not match the URL rule: it goes through the text rule and comes out unchanged. Before you print a value in `href` or `src`, use `esc_url()`.
- **Keys are sanitized too, but that alone doesn't make them safe.** A string key goes through `sanitizeText()`, so no `<` survives — but a lone `"` or `>` left by stripping a tag is not itself dangerous and is not removed; escape a key at render time like any other value, and if you use it as a meta key, option name or column name, check it against an allowlist regardless.
- **Sanitizing is not validating.** The sanitizer never rejects a value: an empty string stays empty, a word in a numeric field stays a word. Validate required fields, formats and allowed values separately, for instance with the validator of [Forms](../05_Forms/index.md).
- **Sanitizing does not check permissions.** Verify the nonce and the user capability before you handle the submission.
- **`null`, booleans and objects pass through unchanged.** `sanitize()` accepts any of these types (for example a decoded JSON body) without a warning or an error; only arrays and strings are actually sanitized.

## See also

- [Sanitizing a single value](02_Sanitizing_a_single_value.md) — the typed sanitizers
- [Reading request data](../04_Http_Foundation/01_Reading_request_data.md) — getting the posted fields and query parameters
- [WordPress: sanitizing data](https://developer.wordpress.org/apis/security/sanitizing/) and [escaping data](https://developer.wordpress.org/apis/security/escaping/)
