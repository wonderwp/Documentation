# Upgrading

This page lists what changes for your code when you move from the previous version of `wonderwp/sanitizer` (PHP 7.1+) to this one.

The public API is mostly unchanged — same class, same container key, one method added (`sanitizeTextarea()`) — but several behaviours changed, some of them breaking.

## Old → New

| Before | Now |
|---|---|
| PHP `>=7.1` | PHP `^8.3`, WordPress 7 |
| `sanitizeData('48.8566')` returns `48` | returns `48.8566` |
| `sanitizeData('-5')` returns `5` | returns `-5` |
| `sanitizeData('01234')` returns `1234` | returns `'01234'` (text) |
| `sanitizeData('report.pdf')` returns `'http://report.pdf'` | returns `'report.pdf'` (text) |
| `sanitizeText()`/`sanitizeUrl()` output is HTML-encoded | not encoded; escape at render time |
| `wwp.sanitizer` defined by the framework loader | defined by the package's `init.php` |

## Breaking changes

### `sanitizeText()` and `sanitizeUrl()` no longer HTML-encode

/!\ **Breaking.** `sanitizeText()` used to run `htmlspecialchars()` after `sanitize_text_field()`, and `sanitizeUrl()` used `esc_url()` (a *display*-context function that encodes `&` as `&#038;`). Both stored an already-encoded value — sometimes double-encoded (`a < b` became, once displayed, `a &lt; b` shown literally instead of `a < b`) — which broke outside an HTML page (e-mail body, CSV export, JSON response) and encouraged printing the result as already-safe HTML. `sanitizeText()` now runs only `sanitize_text_field()`; `sanitizeUrl()` now uses `sanitize_url()` (storage context, no `&` encoding). `sanitizeData()`/`sanitize()` inherit the same change for every string, URL and e-mail branch, and for array keys too.

Migration: escape every sanitized value when you print it — `esc_html()`, `esc_attr()` or `esc_url()` according to the context — exactly as you would for a value you didn't sanitize at all. If your code relied on the old encoding as its only defense against XSS, add that escaping now; this package can no longer do it for you.

### Numbers only convert when nothing would be lost

/!\ **Breaking.** `sanitizeData()` (and `sanitize()`) used to send every `is_numeric()` string to `absint()`/`floatval()`, which silently dropped the sign (`'-5'` → `5`), leading zeros (`'0612345678'` → `612345678`, breaking a phone number or a postcode), a leading `+`, and crashed with a `TypeError` on `PHP_INT_MIN`. A string is now converted only when its form is canonical (no leading zero, no `+`, no exponent, in range); the sign is kept. Anything else — including a value that used to silently lose data — is kept as text, untouched. A native PHP `int`/`float` is always kept exactly, sign included (it used to lose its sign too, via `absint()`).

Migration: if your code relied on getting an `int` back for a non-canonical numeric string (a leading-zero postcode, say), it was already getting corrupted data before this release — check whether you actually want a number or should keep it as text (`Sanitizer::sanitizeText()`). If you relied on `sanitizeData()` never returning a negative number, call `Sanitizer::sanitizeInteger()` explicitly on that field instead, which still never returns a negative value.

### A URL needs an explicit scheme

/!\ **Breaking.** The former URL-detection regular expression took anything shaped like `name.ext` for a domain (`'report.pdf'` became `'http://report.pdf'`) and could take about a millisecond of CPU per value on plain text containing a dot (worse on a large form: catastrophic backtracking). A value is now recognized as a URL only if it starts with `http://` or `https://` and `filter_var(…, FILTER_VALIDATE_URL)` accepts it — checked and validated in linear time. A bare domain or filename now stays as text.

Migration: if you relied on `sanitizeData()` auto-prefixing `http://`, prefix the scheme yourself before sanitizing, or call `Sanitizer::sanitizeUrl()` directly (it still adds `http://` to a schemeless value, same as before).

### Array keys are sanitized too

/!\ **Breaking, narrow.** A string key of the array passed to `sanitizeData()`/`sanitize()` now goes through `sanitizeText()` as well (previously only values were touched). A key containing `& < > " '` changes; a key that sanitizes to an empty string is dropped.

### `null`, booleans and objects no longer warn or crash

`sanitizeData()`/`sanitize()` used to emit a `Deprecated` notice for `null` and throw a `TypeError` for an object (both ended up calling `is_email()`/a regex match on a non-string). These types are now returned unchanged, with no warning. Not breaking: the returned value is the same, only the emitted notice/error is gone.

### The container key comes from the package

`wwp.sanitizer` is no longer hard-coded in the framework loader: the package defines it from its own `init.php`, on the `wonderwp.loader.load` action. Nothing changes for you if your site loads the `init.php` of the `wonderwp/*` packages, which the `autoload-wwp` mu-plugin does. Without it, `$container['wwp.sanitizer']` is undefined: use `Sanitizer::getInstance()` instead, which always works.

## See also

- [Sanitizing request data](01_Sanitizing_request_data.md) — the current rules of `sanitize()`
- [Reference](90_Reference.md) — the container key and the public API
