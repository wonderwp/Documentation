# Upgrading

This page lists what changed since the version built on Respect\Validation 1.x, and how to move a plugin or a theme to the new one.

## Old → New

| Old | New |
|---|---|
| `WonderWp\Component\Form\Validation\Validator` | `Respect\Validation\Validator` (`use Respect\Validation\Validator as v;`). `v::wpNonce()` still works. |
| Respect\Validation `^1.1` | Respect\Validation `^2.5`: renamed rules, new exception API (see below) |
| `maxlength` / `minlength` derived from `v::length()`, `max` / `min` from `v::max()` / `v::min()` | Not derived any more: set them in `inputAttributes` |
| Translation of the message template (`{{name}} must not be empty`) | Translation of the final message (`Name must not be empty`) |
| Container keys `wwp.form.*` defined by the framework loader | Same keys, defined by the package's `init.php`. Nothing to change. |
| PHP `>=7.1` | PHP `^8.3`, and `wonderwp/functions` is now a declared dependency |

## Breaking changes

**The `Validation\Validator` class is removed.** It extended Respect's validator to add the `WpNonce` and `WpTerm` rules. The package now adds its rule namespace to Respect's default factory, so `Respect\Validation\Validator` knows these rules. Replace every `use WonderWp\Component\Form\Validation\Validator` with `use Respect\Validation\Validator`.

**Respect\Validation 2.x.** The rules you pass to fields run on version 2. Check each rule you use against the [list of rules](https://github.com/Respect/Validation/blob/2.5.0/docs/08-list-of-rules-by-category.md): for example `v::numeric()` became `v::numericVal()` and `v::age()` became `v::minAge()`. In your own code, on a validation exception, `getMainMessage()` is now `getMessage()` and `setTemplate()` is now `updateTemplate()`.

**Fewer attributes are derived from the rules.** Only `required` (from `v::notEmpty()`) and `pattern` (from `v::regex()`) remain. If your front end relied on `maxlength`, `minlength`, `max` or `min`, add them to the `inputAttributes` display rule.

**Error messages are translated differently.** The validator now translates the final message, with `{{name}}` already replaced, instead of the template. Translation files that hold templates no longer match: translate each message, or set your messages with the `wwp.formvalidator.exception.triggered` filter (see [Validating submitted data](05_Validating_submitted_data.md)).

## Further breaking changes (security and bug-fix release)

A later release of the package fixed several bugs the sections above don't cover. Each one is also described, in context, on the page it links to.

- **The view escapes by default.** Field values, option labels and error messages now go through `esc_attr()`, `esc_html()` or `esc_textarea()`. `label`, `help`, `before`/`after` and the other HTML display rules are unaffected: they stay trusted HTML. If your project escaped values itself before filling the form (the formerly documented workaround), remove that step: the values are now escaped twice (`&amp;amp;`). See [Rendering a form](04_Rendering_a_form.md#security-considerations).
- **Submitted option choices are checked by default.** A value outside a field's own options, or an array given to a single-value field, is now rejected before your own validation rules run. A field whose options are completed in JavaScript after the form is rendered needs the new display rule `'strictOptions' => false`. See [Validating submitted data](05_Validating_submitted_data.md#validating-a-submission).
- **`HoneyPotField` now rejects a filled value on its own**, with a built-in rule: remove a rule you had added yourself (`v::falseVal()` or similar) to avoid checking it twice. See [Choosing a field type](02_Choosing_a_field_type.md#honeypot).
- **`PasswordField` is never re-rendered or exported**, whatever value it holds: the view always outputs `value=""`, and `toArray()`/`json_encode($form)` excludes its value. A project that relied on it being pre-filled (it never should have been) must read the value from elsewhere. See [Choosing a field type](02_Choosing_a_field_type.md#text-inputs).
- **Error messages are now keyed by rule name, not by the field's label.** `$errors['fullname']` used to be `['Name' => '…']`; it is now `['length' => '…']` (or `['structure' => '…']` for the new option/shape check). Code that only reads every message under the field's own key (`implode(', ', $errors[$field])`, as the default view does) is unaffected; code that reads a specific inner key must use the rule's name instead. See [Validating submitted data](05_Validating_submitted_data.md#reading-errors).
- **`fill()` replaces a field's value instead of merging it with the current one.** A field absent from the data given to `fill()` now becomes empty (`null`, or `[]` for a `multiple` select or a `CheckBoxesField`) instead of keeping whatever value it held — this is what makes an unchecked `CheckBoxField` possible. A project that filled the same form in two passes, relying on the old merge, must now pass every value at once. `fill()` no longer strips backslashes itself either: call it with `wp_unslash($_POST)`, like `validate()`, not with the raw `$_POST` superglobal. `RadioField` and `CheckBoxesField` are now filled too. See [Building a form](01_Building_a_form.md#setting-and-reading-values).
- **Adding a field to an unknown group now warns.** `addField($field, 'typo-group')` still doesn't add the field, but it now triggers `_doing_it_wrong()` instead of failing silently. See [Building a form](01_Building_a_form.md#grouping-fields).
- `v::wpTerm()` and the `pattern` attribute derived from `v::regex()` now work; rules wrapped in `v::optional()` or `v::not()` are seen by the view again (an optional `notEmpty()` adds `required`, `v::regex()` inside `v::optional()` adds `pattern`). Nothing to change if you were already working around these.

## See also

- [Validating submitted data](05_Validating_submitted_data.md) — rules and messages on Respect\Validation 2.x
- [Rendering a form](04_Rendering_a_form.md) — derived attributes
- [Reference](90_Reference.md) — public API
