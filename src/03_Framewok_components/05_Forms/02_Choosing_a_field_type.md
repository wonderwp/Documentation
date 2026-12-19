# Choosing a field type

This page lists the single-value field classes and what each one changes to the default behaviour. Fields that render a list of choices are in [Fields with options](03_Fields_with_options.md).

All classes live in the `WonderWp\Component\Form\Field` namespace and take the four arguments described in [Building a form](01_Building_a_form.md): `($name, $value, array $displayRules = [], array $validationRules = [])`.

## Text inputs

Each class renders an `<input>` with a given `type`, also added as a CSS class.

| Class | `type` | Notes |
|---|---|---|
| `InputField` | `text` | The base class of all the inputs below. |
| `EmailField` | `email` | |
| `PasswordField` | `password` | Never re-rendered: whatever value it holds, the view always outputs `value=""`, and it is excluded from `toArray()`/`json_encode($form)`. |
| `NumericField` | `number` | |
| `UrlField` | `url` | |
| `PhoneField` | `tel` | Adds a `pattern` attribute for international phone numbers. |
| `DateField` | `date` | A `DateTime` value is rendered as `Y-m-d`. |
| `DateTimeField` | `datetime-local` | A `DateTime` value is rendered as `Y-m-d H:i:s`. |
| `TimeField` | `time` | |
| `ColorField` | `color` | |
| `FileField` | `file` | The file itself arrives in `$_FILES`, not in `$_POST`: see [Validating submitted data](05_Validating_submitted_data.md). |
| `HiddenField` | `hidden` | No label, no wrapping `<div>`. |

```php
<?php

use Respect\Validation\Validator as v;
use WonderWp\Component\Form\Field\DateField;
use WonderWp\Component\Form\Field\NumericField;

$form->addField(new NumericField('guests', 2, ['label' => __('Guests', 'my-plugin')], [v::intVal()->between(1, 10)]));
$form->addField(new DateField('date', new \DateTime('tomorrow'), ['label' => __('Date', 'my-plugin')], [v::date('Y-m-d')]));
```

The input type only helps the browser: it doesn't validate anything on the server. Add the matching validation rule (`v::email()`, `v::url()`, `v::intVal()`, `v::date()`…).

## Text areas

- `TextAreaField` renders a `<textarea>` with the value as its content.
- `EditorField` renders the WordPress editor (`wp_editor()`) with the given value. The field is renamed `<name>-editor`, while the editor posts its content under `<name>`. It ignores validation rules: validate `$_POST[<name>]` yourself.

## Checkbox

`CheckBoxField` renders a single checkbox. Its label is placed after the input. The checkbox is checked when the field value equals its `value` attribute, `1` by default:

```php
<?php

use Respect\Validation\Validator as v;
use WonderWp\Component\Form\Field\CheckBoxField;

$form->addField(new CheckBoxField('newsletter', null, ['label' => __('Subscribe to the newsletter', 'my-plugin')]));
$form->addField(new CheckBoxField('terms', null, ['label' => __('I accept the terms', 'my-plugin')], [v::notEmpty()]));
```

To post another value, set `inputAttributes.value`. `BooleanField` is an alias of `CheckBoxField`.

## Buttons

`BtnField` renders a `<button>` whose content is the `label` display rule. Set its type with `inputAttributes.type`. The view already renders a submit button at the end of the form: see [Rendering a form](04_Rendering_a_form.md).

## Nonce

`NonceField($name)` is a hidden field holding `wp_create_nonce($name)`. It carries a validation rule that checks the submitted value with `wp_verify_nonce($value, $name)`: when you validate the form, a missing, expired or forged nonce is an error. You don't pass a value nor a rule.

```php
$form->addField(new \WonderWp\Component\Form\Field\NonceField('contact_nonce'));
```

## Honeypot

`HoneyPotField` is a text input hidden with `display: none`, `aria-hidden` and `tabindex="-1"`, meant to stay empty: bots tend to fill it, screen reader users never see it. Use `HoneyPotField::HONEYPOT_FIELD_NAME` (`raison_societe_name`) as its name. Its default label is a neutral `__('Leave this field empty')`, not a raw translation key.

The field already carries a validation rule that rejects any non-empty value: validating the form fails when the honeypot is filled, with no rule to add yourself.

## Security considerations

- A field type is a rendering hint. Only validation rules, checked on the server, guarantee what you receive. See [Validating submitted data](05_Validating_submitted_data.md).
- Add a `NonceField` to every form that changes data, and check the current user's capabilities in the code that processes it: a nonce is not an authorization.
- `PasswordField` is never re-rendered: filling it from stored data or from the request has no effect on the output.

## See also

- [Fields with options](03_Fields_with_options.md) — selects, radios, checkbox groups, category and page fields
- [Rendering a form](04_Rendering_a_form.md) — display rules shared by all fields
- [Reference](90_Reference.md) — the full list of field classes
