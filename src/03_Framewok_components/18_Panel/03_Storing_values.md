# Storing values

This page shows what the panel manager stores for each field, how values are transformed on the way in and out, and how to read them in your templates.

## One meta per field

Each named field is stored as one post meta, whose key is the field name. On save, the manager deletes the meta, then adds it back with the new value. There is never more than one row per key and post.

To read a value elsewhere, use the meta key and the panel's `formatFromDb()`:

```php
<?php

use MyVendor\Plugin\Library\Panel\BookDetailsPanel;

$isbn    = get_post_meta(get_the_ID(), '_book_isbn', true);
$authors = BookDetailsPanel::formatFromDb(get_post_meta(get_the_ID(), '_book_authors', true)); // an array field

echo esc_html(wp_specialchars_decode($isbn, ENT_QUOTES));
```

Text saved through the default sanitizer (every field except `TextAreaField` and `EditorField`, see below) is stored HTML-encoded: decode it before you escape it, or `&` is shown as `&amp;`. A `TextAreaField` or `EditorField` value is not HTML-encoded by the panel.

## Sanitization of the posted values

Before saving, each **declared field's** posted value is sanitized according to the field's type, not its shape:

- `EditorField` → `wp_kses_post()` (keeps the HTML tags allowed in a post, strips the rest);
- `TextAreaField` → `sanitize_textarea_field()` (keeps line breaks, strips tags and invalid characters);
- every other field (`InputField`, `CheckBoxField`, `SelectField`…) → `Sanitizer::sanitizeText()` (see [Sanitizing a single value](../14_Sanitizer/02_Sanitizing_a_single_value.md)): a number loses its sign and its leading zeros, text loses its tags and is HTML-encoded, strings shaped like `name.ext` are taken for URLs;
- an array value (`CheckBoxesField`, or a `SelectField` with `multiple`) is sanitized key by key, with the same rule per entry;
- a value that isn't a scalar or an array after this is rejected (not stored).

Only the keys declared as fields are read from the posted form: a key you didn't declare as a field is never stored. **An array posted for a field that doesn't declare one is rejected**, not stored — only `CheckBoxesField` and a multiple `SelectField` accept an array.

There is no way to choose another sanitizer per field beyond picking the field type. Keep fields whose value doesn't survive these rules (phone numbers, rich HTML through anything but an `EditorField`) out of panels, or store them with your own `save_post` callback, using the typed sanitizers of [Sanitizing a single value](../14_Sanitizer/02_Sanitizing_a_single_value.md).

## Empty values are not stored

A value that PHP considers empty is not stored, and the meta is deleted: an empty string, `'0'`, `0`, an unchecked checkbox. A field can't hold the value `0`.

## Formatting on the way in and out

The panel class decides how a value is written and read, with two static methods of `WonderWp\Component\Panel\PostFieldPanel\PostFieldPanel`:

- `formatToDb($value)`: arrays and objects are encoded with `wp_json_encode($value, JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES)`. The value is expected unslashed (as the field gave it); `add_post_meta()` is called with `wp_slash()` applied to it, which `add_metadata()` then undoes once before storing — the usual WordPress slashing contract for request data;
- `formatFromDb($value)`: `'on'` becomes `1`, a PHP-serialized string is unserialized with `allowed_classes => false` (metas written by former versions), and a JSON array or object is decoded to an array.

Backslashes and non-ASCII characters are preserved for any value saved by the current version: `C:\temp` is stored and read back as `C:\temp`.

### Reading values saved before this fix

A JSON array saved by a version of the package before this fix lost its backslashes, and inside it, a `u` followed by four hexadecimal characters could be misread as a Unicode escape (`menu2024` came back as `men․`). `formatFromDb()` still self-heals this specific, pre-existing shape on read — it is a deliberate backward-compatibility quirk for old data, not a bug to fix again, and it never touches a value saved by the current version. **Existing stored data is not migrated by this release** (see [Upgrading](99_Upgrading.md)): both the old and the new encoding are read correctly by `formatFromDb()`, so nothing needs to change for already-stored values.

To store values differently, override both methods in your panel class — they are static, so the manager calls the version of your class. For instance, to drop the `unserialize()` fallback once no meta of the panel was ever written by a former version of the package:

```php
public static function formatFromDb($value)
{
    $isJson = is_string($value) && in_array($value[0] ?? '', ['[', '{'], true) && json_validate($value);

    return $isJson ? json_decode($value, true) : $value;
}
```

## Values grouped in one meta

A field whose `inputAttributes.name` is an array path, such as `book_details[isbn13]`, is saved twice:

- its own value, under its field name;
- the composed value, JSON-encoded, under the meta `book_details`, built **only from the keys you declared as fields** under that path — not from everything posted under that name.

On the edit screen, the manager first looks into the meta named after the panel id. Name the array after the panel id if you want the grouped meta to fill the fields.

## Security considerations

- **Stored strings that look PHP-serialized are unserialized when the box is displayed, with `allowed_classes => false`**: a meta value such as `O:8:"stdClass":0:{}` can no longer be reconstructed into an object, only into an array of scalars. This applies to every `unserialize()` call the panel makes, whatever wrote the meta. Keep panel metas protected anyway (see below), and only write them through the panel.
- **Every registered panel's meta keys are hidden from the "Custom Fields" box**, whether or not they start with `_`: `registerPanel()` hooks `is_protected_meta` for the panel's id and every field name (and composed index) the first time any panel is registered. This stops another user editing them through that box with no sanitization, from the moment the panel is registered for the request.
- **A grouped meta is built only from the fields you declared**, not from everything posted under that name (see above).
- **Escape on output.** Stored text is HTML-encoded once by the default sanitizer (not by `TextAreaField` or `EditorField`, see above), but numbers, URLs, e-mails and decoded arrays are not. Print with `esc_html()`, `esc_attr()` or `esc_url()` according to the context.

## See also

- [Showing and saving panels](02_Showing_and_saving_panels.md) — when values are read and saved
- [Sanitizer](../14_Sanitizer/index.md) — the rules applied to every posted value
- [Upgrading](99_Upgrading.md) — from `serialize()` to JSON
- [get_post_meta()](https://developer.wordpress.org/reference/functions/get_post_meta/)
