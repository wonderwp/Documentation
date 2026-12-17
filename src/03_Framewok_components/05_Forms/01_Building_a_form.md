# Building a form

This page shows how to get a form object, add fields to it, group them, and read or set their values.

## Getting a form

The container holds a factory under the `wwp.form.form` key: each read returns a new, empty `WonderWp\Component\Form\Form`. The key is registered by the package itself, you don't declare it.

```php
<?php

use WonderWp\Component\DependencyInjection\Container;
use WonderWp\Component\Form\FormInterface;

/** @var FormInterface $form */
$form = Container::getInstance()['wwp.form.form'];
$form->setName('contact-form');
```

The name is optional. The default view adds it as a CSS class on the `<form>` tag, next to `wwpform`.
`new Form($name, $fields)` works too: the form has no dependency.

## Adding fields

A field is an object implementing `WonderWp\Component\Form\Field\FieldInterface`. Every field shipped with the package extends `WonderWp\Component\Form\Field\AbstractField` and takes the same four constructor arguments:

| Argument | Type | Purpose |
|---|---|---|
| `$name` | `string` | The field name. It is also the default `name` and `id` of the HTML input, and the key of its value in `getValues()`. |
| `$value` | `mixed` | The current value. Required (no default) for `ColorField`, `DateField`, `DateTimeField`, `EmailField`, `NumericField`, `PasswordField`, `TimeField` and `UrlField`: pass `null`. |
| `$displayRules` | `array` | How the field is rendered: label, help text, HTML attributes. See [Rendering a form](04_Rendering_a_form.md). |
| `$validationRules` | `array` | A list of Respect\Validation validators. See [Validating submitted data](05_Validating_submitted_data.md). |

```php
<?php

use Respect\Validation\Validator as v;
use WonderWp\Component\Form\Field\EmailField;
use WonderWp\Component\Form\Field\InputField;
use WonderWp\Component\Form\Field\TextAreaField;

$form
    ->addField(new InputField('fullname', null, ['label' => __('Name', 'my-plugin')], [v::notEmpty()]))
    ->addField(new EmailField('email', null, ['label' => __('Email', 'my-plugin')], [v::notEmpty()->email()]))
    ->addField(new TextAreaField('message', null, ['label' => __('Message', 'my-plugin')]));
```

`addField()` returns the form, so calls can be chained. Fields are stored by name: adding a second field with the same name replaces the first one. `addField(null)` is ignored.

Other field methods: `getField($name)`, `getFields()`, `setFields(array $fields)` and `removeFields(array $names)`. The available field classes are listed in [Choosing a field type](02_Choosing_a_field_type.md) and [Fields with options](03_Fields_with_options.md).

## Grouping fields

A `WonderWp\Component\Form\FormGroup` is rendered as a `<fieldset>` with a `<legend>`. Declare the group first, then pass its name as the second argument of `addField()`:

```php
<?php

use WonderWp\Component\Form\Field\InputField;
use WonderWp\Component\Form\FormGroup;

$form->addGroup(new FormGroup('identity', __('Your identity', 'my-plugin')));
$form->addField(new InputField('fullname', null, ['label' => __('Name', 'my-plugin')]), 'identity');
```

- The third argument of `FormGroup` is an array of HTML attributes for the `<fieldset>`. In the admin, the group also gets the `postbox` and `form-group-<name>` classes.
- If the group doesn't exist, the field is not added: `addField()` triggers `_doing_it_wrong()` and the field is dropped. Always call `addGroup()` first.
- Grouped fields are rendered after the ungrouped ones, group by group. They are validated and filled like the others.

Group methods on the form: `getGroup($name)`, `getGroups()`, `setGroups(array $groups)`, `removeGroup($name)`.

## Setting and reading values

- `getValues()` returns `[fieldName => value]` for every field, grouped ones included.
- `fill(array $data)` sets the value of each field from `$data`, **replacing** whatever value it held before. It follows the HTML name of the input, so a field rendered as `address[city]` reads `$data['address']['city']`, and a radio group (`RadioField`) or checkbox group (`CheckBoxesField`) is filled from its own submitted shape (see [Fields with options](03_Fields_with_options.md)). A field missing from `$data` becomes empty: `null`, or `[]` for a `multiple` select or a `CheckBoxesField`. This is also how an unchecked `CheckBoxField` is detected — the browser sends nothing for it, so it becomes `null` and renders unchecked.
- `fill()` passes the value through as submitted: call it with `wp_unslash($_POST)`, like `validate()`, not with the raw `$_POST` superglobal.

```php
$form->fill(wp_unslash($_POST));
$values = $form->getValues(); // ['fullname' => '…', 'email' => '…', 'message' => '…']
```

Filling a form with submitted values and rendering it again is safe by default: the view escapes what it prints. See [Rendering a form](04_Rendering_a_form.md).

## Exporting a form

`toArray()` (and `json_encode($form)`) export the form, its fields and their rules as an array, for a JavaScript front end for example. Validation rules are exported as their class names only.

## See also

- [Choosing a field type](02_Choosing_a_field_type.md) — the field classes and their specific behaviour
- [Rendering a form](04_Rendering_a_form.md) — display rules and render options
- [Validating submitted data](05_Validating_submitted_data.md) — validation rules and errors
- [Reference](90_Reference.md) — public API of `FormInterface` and `FormGroup`
