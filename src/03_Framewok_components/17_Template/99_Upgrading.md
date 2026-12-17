# Upgrading

This page lists what changes when you move to the current version of `wonderwp/template`, which closes a CSRF and output-escaping gap on the options page and fixes six smaller bugs.

## Old → new

| Before | Now | What to do |
|---|---|---|
| Saving options checked nothing: no nonce, no capability | A valid nonce and `current_user_can($optionsCapability)` are required; `$optionsCapability` defaults to `edit_pages`, matching what every known WonderWp module already grants its admin menu | Nothing, for a page reachable through the usual WonderWp module menu. If your page should be locked down further, pass `'optionsCapability' => 'manage_options'` to `render()`. See [Building an options page](04_Building_an_options_page.md). |
| Option labels, descriptions and stored values were printed raw | Everything is escaped (`esc_html()`, `esc_attr()`, `wp_kses_post()` for the description) | Nothing, unless you relied on raw HTML in a label — use the description for that, it allows safe markup. |
| A saved password was re-displayed in its field | A password field is always rendered empty; leaving it empty on submit keeps the stored value | Nothing. |
| The submit button always read "Sauvegarder" (hardcoded, no translation domain) | It reads "Save" by default, in English; pass `'submitLabel' => __('Sauvegarder', 'my-domain')` to keep your own wording | Pass `submitLabel` if you need the old label or a different language. |
| The four `wwp.views.*` container keys returned the same view instance for the whole request | Each read returns a fresh instance (`$container->factory(...)`) | Nothing for normal use. If you kept a reference to a view across two `Container::getInstance()['wwp.views.*']` calls expecting the same object, that no longer holds. |
| `t_tabs.php` read `$request->get('tab')` / `$request->get('page')` and removed `tab` from the shared request | Reads `$request->query->all()` without mutating the shared request | Nothing, unless another fragment relied on `tab` being absent from the request after the tabs rendered. |
| `t_list.php` called `wp_redirect()` with a dead `exit` path when the page number was clamped | `WP_List_Table::get_pagenum()` clamps the page itself; no redirect | Nothing. |

## Breaking changes

**Options page capability.** Saving now requires `current_user_can($optionsCapability)`, default `edit_pages`. Before this fix, saving checked no capability at all, so any logged-in admin page visitor with access to the URL could change the stored options; the default was chosen to match what every known WonderWp module already grants its own admin menu (`WwpAdminChangerService::$DEFAULTMODULECAP`), so an ordinary editor who could save before still can. If your page's menu grants something stricter than `edit_pages`, or you want this one page locked down further, pass that capability as `optionsCapability` — otherwise a user without even `edit_pages` will see "Save" silently stop working (the save is now rejected; the page itself does not error).

**Password fields never re-display.** A password-type option is now always rendered as an empty field, and submitting it empty leaves the stored secret untouched. Code or tests that read the rendered HTML to recover a previously-saved password value will no longer find it there.

**Submit button label and translation domain.** The button text is no longer the hardcoded, domain-less `__('Sauvegarder')`. It defaults to the English string `'Save'` and is only translated if you pass your own translated string as `submitLabel`.

## What no longer works

- Saving the options form without a valid nonce and the required capability: the submission is silently ignored (the form re-renders with the previously stored values).
- Reading a stored password back out of the rendered options page HTML.

## See also

- [Building an options page](04_Building_an_options_page.md)
- [Rendering an admin page](01_Rendering_an_admin_page.md)
