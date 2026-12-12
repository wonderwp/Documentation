# Upgrading

This page lists what changed in `wonderwp/panel` since 1.2 and how to migrate a panel written for the former version.

## Old → new

| Before | Now |
|---|---|
| `WonderWp\Component\Panel\Panel` | `WonderWp\Component\Panel\PostFieldPanel\PostFieldPanel` (see [Defining a panel](01_Defining_a_panel.md)) |
| `WonderWp\Component\Panel\PanelInterface` | `WonderWp\Component\Panel\PostFieldPanel\PostFieldPanelInterface` |
| `getPostTypes()`, `setPostTypes()` | `getScreens()`, `setScreens()` |
| `$panel->formatToDb()`, `$panel->formatFromDb()` (instance methods) | `static formatToDb()`, `static formatFromDb()` |
| arrays stored with `serialize()` | arrays stored as JSON |
| PHP >= 7.1 | PHP ^8.3 |

`Panel` and `PanelInterface` still work: `Panel` is now an empty subclass of `PostFieldPanel` that implements `PanelInterface`, and the manager accepts it. They are deprecated and will be removed in a future major version.

## Breaking changes

**Meta keys changed.** The former version stored, for a panel `book_details` with a field `isbn`:

- the meta `book_details`: every field of the panel, serialized;
- the meta `book_detailsisbn`: the field alone.

The new version stores the meta `isbn` only (the field name), and no longer writes the panel meta. Consequences for existing posts:

- the edit screen now reads the current `isbn` meta **before** the old `book_details` meta (see [Showing and saving panels](02_Showing_and_saving_panels.md)), so a post that still has only the legacy metas keeps showing and saving them correctly, and a post with both shows the current one;
- queries and templates that read `book_detailsisbn` directly must read `isbn`.

To migrate the legacy metas to their new keys, and stop carrying both, run the bundled WP-CLI command once per panel:

```bash
wp panel migrate-legacy-meta book_details --fields=isbn
wp panel migrate-legacy-meta book_details --fields=isbn --dry-run # preview only, nothing is written or deleted
```

For every post that has the panel's legacy meta (`book_details`), it copies each listed field's legacy value (`book_detailsisbn`) into its new key (`isbn`) — unless that key already has its own value, which is never overwritten — then deletes the panel meta and the legacy per-field metas.

**Format methods are static.** A subclass that overrides `formatToDb()` or `formatFromDb()` as instance methods now fails at load time ("Cannot make static method non static"). Add `static` to both methods, and replace `$this` in their body by `static::`.

**Typed getters and setters.** The panel now extends `WonderWp\Component\Panel\Metabox\Metabox`, whose methods are typed: `getId(): string`, `setId(string $id): static`, `getTitle(): string`, `setTitle(string $title): static`. A subclass that overrides one of them without these types fails at load time. Align the signatures, or remove the overrides: the base class stores the values itself.

**Arrays are stored as JSON.** New saves write array values with `json_encode()` instead of `serialize()`. Metas written by the former version are still read: `formatFromDb()` unserializes them. Code that reads the metas directly with `get_post_meta()` now receives a JSON string for values saved after the upgrade: decode it with `formatFromDb()` of your panel (see [Storing values](03_Storing_values.md)).

**The panel can take its values from the constructor.** `new BookPanel('book_details', 'Book details', null, ['book'])` sets id, title and post types. Panels built with the setters keep working.

## Security fixes in this release

This release closes several gaps in `savePanels()` and the way values are stored. For most integrations nothing changes — but if your code relied on the old behavior, these are breaking:

- **`savePanels()` now checks a nonce.** It's printed automatically by `displayPanel()`, scoped to the panel and the post id. A call to `savePanels()` for a panel whose box was never actually displayed in that request (a custom save flow that doesn't render the box first, or that doesn't forward the nonce field) now silently skips that panel instead of saving. Register and display the panel through `load-post.php` / `load-post-new.php` as shown in [Showing and saving panels](02_Showing_and_saving_panels.md), and nothing else to do.
- **`edit_post` is now checked for every post type**, not only pages. A flow where the saving user doesn't have `edit_post` on that particular post/post type now skips saving instead of writing anyway.
- **`savePanels()` takes `$postId` and `$post` as optional arguments** (`savePanels($postId = 0, $post = null)`). Passing the hook's own arguments is preferred; the legacy call with no argument still works, falling back to the request.
- **An array value is now rejected for a field that doesn't declare one.** Only `CheckBoxesField` and a multiple `SelectField` accept an array; any other field posted an array (tampered or malformed input) used to store it as-is, now stores nothing for that field.
- **Posted values are sanitized per field type**, not with one global, shape-based sanitizer. See [Storing values](03_Storing_values.md) for the exact mapping. One visible effect: a numeric string posted for a `CheckBoxesField` entry is no longer coerced to an int — `['a' => '1']`, not `['a' => 1]`.
- **A composed/grouped meta is built only from the fields you declared**, not from everything posted under that array's name.
- **Arrays and objects are JSON-encoded without stripping backslashes**, and non-ASCII characters are kept as-is rather than escaped. Values already stored by a former version are still read correctly; see [Storing values](03_Storing_values.md).

## Other changes

- **Value lookup.** Before showing a field, the manager now looks, in order, at the current post meta named after the field, the legacy meta named after the panel id, the same with the panel id removed, then the value set on the field (its default) — used only as a last resort, when nothing was ever saved (see [Showing and saving panels](02_Showing_and_saving_panels.md)). It's safe to give a field a default value.
- **Sanitization.** Posted values now go through a per-field sanitizer, chosen by the field's type, instead of one sanitizer applied by value shape (see [Storing values](03_Storing_values.md)).

## See also

- [Defining a panel](01_Defining_a_panel.md) — the new panel class
- [Storing values](03_Storing_values.md) — JSON storage and the format methods
- [Reference](90_Reference.md) — deprecated symbols
