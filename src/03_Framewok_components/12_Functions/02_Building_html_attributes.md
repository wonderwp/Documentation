# Building HTML attributes

`paramsToHtml()` turns an array of `attribute => value` pairs into the matching HTML attribute string, the way `wonderwp/form`'s view renderer and `wonderwp/template`'s option helper build tag attributes.

## Usage

```php
<?php

use function WonderWp\Functions\paramsToHtml;

echo '<input type="text"' . paramsToHtml([
    'class'    => ['form-control', 'is-required'],
    'disabled' => null,
    'data-id'  => 42,
]) . '>';
// <input type="text" class="form-control is-required" disabled data-id="42">
```

For each `$key => $val` pair:

- the **key** is checked first: it must be a valid HTML attribute name (no whitespace, `"`, `'`, `>`, `/`, `=`, or control character). An invalid key is dropped — nothing is written for it. Framework-friendly names such as `@click`, `:class` or `data-*` are accepted;
- an **array** value is flattened to its scalar entries, joined with a single space — `['form-control', 'is-required']` becomes `"form-control is-required"`. A non-scalar entry (another array, an object without the right shape) is dropped instead of producing a PHP warning;
- an **object** value is cast with `__toString()` if it has one, otherwise it is silently replaced with an empty string;
- a **`null`** value renders the bare attribute name with no `=`, for boolean HTML attributes such as `disabled` or `checked`;
- any other value is cast to string, passed through `strip_tags()`, then escaped for a double-quoted attribute, and wrapped in double quotes.

## Security considerations

**What it protects against.** The value is passed through `strip_tags()` (so `'<strong>val1</strong>'` becomes `'val1'`: a value cannot inject a sibling tag) and then through `htmlspecialchars(…, ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8', false)`, which escapes `"`, `'`, `&`, `<` and `>`. A value containing a literal `"` can no longer close the attribute early. The `false` double-encode flag means an already-escaped value (for example one that already went through `esc_attr()`) is not re-encoded. The attribute name is checked against the same character set the HTML5 parser itself uses for attribute names, and an invalid one is dropped rather than written as-is.

Verified: `paramsToHtml(['class' => 'x" onmouseover="alert(1)" y="'])` now returns ` class="x&quot; onmouseover=&quot;alert(1)&quot; y=&quot;"` — a single attribute with a literal-looking value, not three. `paramsToHtml(['x onmouseover=alert(1) y' => 'v'])` returns `''`: the key is refused outright.

**What it does not protect against:**

- **URLs are not validated.** `paramsToHtml(['href' => 'javascript:alert(1)'])` still renders `href="javascript:alert(1)"` unchanged — no attribute function here checks the URL scheme. Pass `href`, `src` and `action` values through `esc_url()` yourself before building the array.
- A `null` value never renders as `key=""`: it always renders as the bare `key`. If you need a real empty-string attribute, pass `''`, not `null`.

**Breaking change (this is the Medium-severity fix [FN-001](https://github.com/wonderwp/Functions)):** a value that relied on an unescaped `"` to add a second attribute now renders as literal text instead (this was never a supported pattern — if you need two attributes, pass two keys). A key that is not a valid HTML attribute name is now silently dropped where it used to be written raw.

## See also

- [Array and string helpers](01_Array_and_string_helpers.md)
- [Forms](../05_Forms/index.md) — a real-world caller of `paramsToHtml()`
- [Reference](90_Reference.md) — full public API
