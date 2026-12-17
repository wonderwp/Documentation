# Building an options page

This page shows how the options view turns an array of option definitions into a settings form that saves WordPress options.

## Rendering the options view

```php
public function settingsAction()
{
    \WonderWp\Component\DependencyInjection\Container::getInstance()['wwp.views.optionsAdmin']
        ->registerFrags($this->manager->getConfig('prefix'))
        ->render([
            'title'   => get_admin_page_title(),
            'tabs'    => $this->getTabs(),
            'options' => [
                ['type' => 'title', 'desc' => esc_html__('Loans', 'library')],
                ['id' => 'library_loan_days', 'type' => 'text', 'name' => esc_html__('Loan duration (days)', 'library'), 'desc' => '', 'std' => '21'],
                ['id' => 'library_reminders', 'type' => 'checkbox', 'name' => esc_html__('Reminders', 'library'), 'desc' => esc_html__('Send a reminder before the due date', 'library')],
            ],
        ]);
}
```

Add a tab with `'action' => 'settings'` to reach it. The fragment checks a nonce and a capability before saving, and escapes every value it prints — see [Saving and security](#saving-and-security) below for what that covers and what it does not.

## Option definitions

Each entry of `options` is one row. `id` is the WordPress option name, and also the `name` and `id` of the field. Pass already-translated strings for `name` and `desc`: the fragment prints them as-is, with no text domain of its own.

| `type` | Keys read | Renders |
|---|---|---|
| `text`, `password` | `id`, `name`, `desc`, `std` | An `<input>`. Value: the stored option, or `std` when it is empty. A `password` field is always rendered empty, whether or not a value is stored. |
| `textarea` | `id`, `name`, `desc`, `std`, `options` (`['cols' => …, 'rows' => …]`) | A `<textarea>`. |
| `select` | `id`, `name`, `std`, `options` (`[value => label]`), `attributes` (optional, HTML attributes) | A `<select>`. |
| `radio` | `id`, `name`, `std`, `options` (`[value => label]`) | One radio button per option. |
| `checkbox` | `id`, `name`, `desc` (label of the box) | A checkbox with the value `true`. |
| `title` | `desc` | Closes the current table and opens a group: an `<h3>` and a new table, both with `data-group="<sanitize_title(desc)>"`. |

A missing `id` or `type` skips the row silently. Other types are skipped too.

Other variables of the fragment:

- `formAttributes` — HTML attributes of the `<form>`, merged with `method="post"`.
- `notification` — HTML printed above the form.
- `optionsCapability` — the capability required to save (default `edit_pages`, matching what every WonderWp module's admin menu already grants). Pass a stricter one, e.g. `'optionsCapability' => 'manage_options'`, to lock a given page down to admins only.
- `submitLabel` — the submit button's text (default `'Save'`, no text domain: pass an already-translated string to change it).

## Saving and security

The save happens **inside the fragment**, while the page renders: on a `POST` that carries a non-empty `saveOptions` field (the form sends it) together with a valid `_wwp_options_nonce` nonce and a user who has `optionsCapability`, each option with a declared `id` and `type` is saved. Anything else — no nonce, wrong nonce, missing capability — shows an error notice and saves nothing.

- A field absent from the POST does **not** wipe its option (an explicit empty value still does). The one exception is `checkbox`: since an unchecked box is never sent by the browser, its absence is what means "unchecked", so it is still saved as an empty string.
- `select` and `radio` values outside the declared `options` choices are ignored (the option keeps its previous value) instead of being stored as-is.
- `text` is sanitized with `sanitize_text_field()`, `textarea` with `sanitize_textarea_field()`. Add a `'sanitize' => 'wp_kses_post'` (or any callable) key to a definition to use your own sanitizer instead — useful for a field that must keep some HTML.
- Every value the fragment prints back — the stored value, option labels, `select`/`radio` choices, the title group — is escaped (`esc_attr()`, `esc_html()`, `esc_textarea()` or `wp_kses_post()` for `desc`, which is trusted HTML by contract).
- A `password` field is never reflected back, whether a value is stored or not: an empty submission keeps the previously stored secret (there is no way to clear one from this form; replace the fragment if you need that).

```php
// Lock a sensitive page down to admins only, instead of the edit_pages default:
->render([
    'options'           => [ /* … */ ],
    'optionsCapability' => 'manage_options',
]);
```

### What is still your responsibility

| Risk | What you do |
|---|---|
| Stricter validation | `select`/`radio`/`checkbox`/`password` are handled; a `text`/`textarea` beyond `sanitize_text_field()`/`sanitize_textarea_field()` (a URL, a number) still needs a `sanitize` callable, or validation in your own action after the fact. |
| Field identifiers | Only use `[a-z0-9_-]` in `id`: it is not escaped in the `for`/`id`/`name` HTML attributes (developer-supplied, not request data). |
| Clearing a secret | There is no UI to erase a stored `password` value; add your own action if you need one. |

## See also

- [Rendering an admin page](01_Rendering_an_admin_page.md) — views, fragments, tabs
- [register_setting()](https://developer.wordpress.org/reference/functions/register_setting/) — an alternative built on WordPress's own Settings API
- [Overriding the default fragments](06_Overriding_the_default_fragments.md) — your own options fragment
