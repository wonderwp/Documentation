# Defining a panel

This page shows how to write a panel: its id, its title, the post types it shows on, and its fields.

## A panel class

A panel holds what you would pass to [add_meta_box()](https://developer.wordpress.org/reference/functions/add_meta_box/), plus a list of form fields. In a plugin, give each panel its own class, for instance `includes/Panel/BookDetailsPanel.php`:

```php
<?php

namespace MyVendor\Plugin\Library\Panel;

use WonderWp\Component\Form\Field\CheckBoxField;
use WonderWp\Component\Form\Field\InputField;
use WonderWp\Component\Form\Field\TextAreaField;
use WonderWp\Component\Panel\PostFieldPanel\PostFieldPanel;

class BookDetailsPanel extends PostFieldPanel
{
    public function __construct()
    {
        parent::__construct('book_details', esc_html__('Book details', 'my-plugin'), null, ['book']);

        $this->setFields([
            new InputField('_book_isbn', null, ['label' => esc_html__('ISBN', 'my-plugin')]),
            new TextAreaField('_book_summary', null, ['label' => esc_html__('Summary', 'my-plugin')]),
            new CheckBoxField('_book_featured', null, ['label' => esc_html__('Featured', 'my-plugin')]),
        ]);
    }
}
```

Then register `new BookDetailsPanel()` with the panel manager, as shown in [Showing and saving panels](02_Showing_and_saving_panels.md).

## `PostFieldPanelInterface`

`WonderWp\Component\Panel\PostFieldPanel\PostFieldPanel` declares `WonderWp\Component\Panel\PostFieldPanel\PostFieldPanelInterface` itself, so any subclass does too, and so does a plain `new PostFieldPanel(...)` — the manager's `registerPanel()` accepts all of them directly. There is no need to add `implements PostFieldPanelInterface` yourself any more.

## Constructor arguments

`PostFieldPanel` extends `WonderWp\Component\Panel\Metabox\Metabox`, whose constructor takes, in this order:

| Argument | Used by the manager | Purpose |
|---|---|---|
| `string $id` | yes | Identifies the panel. The meta box gets the HTML id `<id>_custombox`. Use a slug: lowercase letters, digits, `_` and `-`. |
| `string $title` | yes | The meta box title. WordPress prints it as HTML: escape it (`esc_html__()`). |
| `?callable $callback` | **no** | Ignored: the manager always renders the fields itself with `displayPanel()`. Pass `null`. |
| `?array $screens` | yes | The post types (or screen ids) the box shows on, for instance `['book']`. |
| `string $context` | yes | Forwarded to `add_meta_box()`. Use the `CONTEXT_*` constants of `WonderWp\Component\Panel\Metabox\MetaboxInterface`. |
| `string $priority` | yes | Forwarded to `add_meta_box()`. Use the `PRIORITY_*` constants. |
| `?array $callbackArgs` | yes | Forwarded to `add_meta_box()`'s `$callback_args`. |

Every argument has a setter (`setId()`, `setTitle()`, `setScreens()`…) and a getter.

**Give screens.** Without screens (`null`), the box shows nowhere, and `savePanels()` skips the panel for every post (no screen ever matches).

`getPostTypes()` and `setPostTypes()` still exist as deprecated aliases of `getScreens()` and `setScreens()`.

## Fields

`setFields()` takes a list of fields from [wonderwp/form](../05_Forms/index.md): `InputField`, `TextAreaField`, `CheckBoxField`, `SelectField`… See [Choosing a field type](../05_Forms/02_Choosing_a_field_type.md).

- **The field name is the meta key.** `_book_isbn` is read from and saved to the `_book_isbn` post meta. Two panels with a field of the same name share the meta.
- **Prefix field names with `_`.** WordPress then treats the meta as protected: it doesn't list it in the "Custom Fields" box, and users can't edit it from there. See Security considerations below.
- **Don't use the name of a field of the edit screen** (`post_title`, `content`, `tags_input`…): the manager reads the whole posted form, so the panel would store that value too.
- **A default value on the field is only a fallback.** The manager shows, in order, the current post meta, the legacy per-panel meta, then the field's own default — the default is used only when nothing was ever saved. It's safe to give a field a default value for a new post.
- **Display rules and validation rules.** Labels, help texts and HTML attributes work as in any form. Validation rules are not checked when the panel is saved: only their `required` attribute is rendered.

Panels with the same id replace each other. A panel added to the manager stays there for the whole request.

## Security considerations

- **Escape the title and every label you build from data you don't control.** The form view prints labels, help texts and option labels as they are (see [Rendering a form](../05_Forms/04_Rendering_a_form.md)), and WordPress prints the box title as HTML.
- **Every field of a registered panel is hidden from the "Custom Fields" box**, whether or not its name starts with `_`: the manager hooks `is_protected_meta` for each registered panel's field keys and panel id. Prefixing with `_` still follows WordPress convention and protects the meta before the panel registers it (for instance, in a REST request).
- **Keep the panel to what the post type needs.** `savePanels()` checks that the current user can `edit_post` the resolved post, but nothing finer: whoever can edit the post can change every field of its panels. To hide a field from some roles, don't add it to the panel for them (check `current_user_can()` when you build the field list).

## See also

- [Showing and saving panels](02_Showing_and_saving_panels.md) — registering the panel
- [Storing values](03_Storing_values.md) — what is stored for each field
- [Forms](../05_Forms/index.md) — field classes and display rules
- [Reference](90_Reference.md) — public API of `Metabox` and `PostFieldPanel`
