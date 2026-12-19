# Fields with options

This page shows the fields that offer a list of choices: selects, radio buttons, checkbox groups, and the fields that list categories or pages.

All of them implement `WonderWp\Component\Form\Field\OptionsFieldInterface`: their choices are an array `[value => label]`, set with `setOptions()` (or `addOption($value, $label)`) and read with `getOptions()`.

## Select

`SelectField` renders a `<select>`. The option whose key equals the field value is selected.

```php
<?php

use Respect\Validation\Validator as v;
use WonderWp\Component\Form\Field\SelectField;

$options = ['' => __('Choose a topic', 'my-plugin'), 'sales' => __('Sales', 'my-plugin'), 'support' => __('Support', 'my-plugin')];

$topic = new SelectField('topic', 'support', ['label' => __('Topic', 'my-plugin')], [v::notEmpty()->in(['sales', 'support'])]);
$topic->setOptions($options);
$form->addField($topic);
```

- **Multiple select**: set `inputAttributes.multiple` to `true`. The input is named `topic[]` and the value is a list: `['sales', 'support']`.
- **Option groups**: an option whose label is an array becomes an `<optgroup>`: `['Europe' => ['fr' => 'France', 'de' => 'Germany']]`.
- A submitted value outside the options is rejected before your own rules run (see [Validating submitted data](05_Validating_submitted_data.md)); adding an `in()` rule, as above, is no longer required but still works. If the options are completed in JavaScript after the form is rendered, set the display rule `'strictOptions' => false` so a choice the field didn't start with is still accepted.

## Radio buttons

`RadioField` renders one radio input per option, inside a wrapping `<div>`. Set the options, then call `generateRadios()`, which creates the inputs:

```php
<?php

use Respect\Validation\Validator as v;
use WonderWp\Component\Form\Field\RadioField;

$size = new RadioField('size', 'm', ['label' => __('Size', 'my-plugin')], [v::notEmpty()->in(['s', 'm', 'l'])]);
$size->setOptions(['s' => 'S', 'm' => 'M', 'l' => 'L'])->generateRadios();
$form->addField($size);
```

- The value is the key of the checked option, as a string: `'m'`, not `['m']`.
- Each radio is a sub-field named `<name>__<key>`, with the id `<name>__<key>`. All of them post under `<name>`.
- `generateRadios()` takes an optional array of display rules per option key, to customize one radio: `generateRadios(['l' => ['wrapAttributes' => ['class' => ['radio-large']]]])`.
- With a `notEmpty()` rule, the **first** radio gets the `required` attribute (a radio group is required as a whole; repeating it on every input would be redundant), and the group label gets the required marker.
- The validation rules belong to the `RadioField` itself, not to the radios: they are checked against `$data['<name>']`.

## Checkbox groups

`CheckBoxesField` renders one checkbox per option. Set the options, then call `generateCheckBoxes()`:

```php
<?php

use WonderWp\Component\Form\Field\CheckBoxesField;

$colors = new CheckBoxesField('colors', ['red' => 'red'], ['label' => __('Colors', 'my-plugin')]);
$colors->setOptions(['red' => __('Red', 'my-plugin'), 'blue' => __('Blue', 'my-plugin')])->generateCheckBoxes();
$form->addField($colors);
```

- Each checkbox is named `<name>[<key>]` and posts its key as value. The browser sends `colors[blue]=blue` for a checked box.
- The value of the group has the same shape: `[key => key]` for each checked box. A plain list such as `['red']` checks nothing.
- `generateCheckBoxes()` takes an optional array of display rules per option key, like `generateRadios()`.

## Categories and pages

These fields fill their options from WordPress when they are built.

| Class | Renders | Options |
|---|---|---|
| `CategoryField` | select | Categories under the 5th argument `$parentCategory`, indented by depth. Pass `0` for all categories. |
| `TranslatedCategoryField` | select | Categories under `$parentCategory`, labelled `__('term_<slug>')`. |
| `CategoryRadioField` | radios | Categories under the 5th argument `$parent` (default `0`). |
| `CategoriesCheckBoxesField` | checkbox group | Categories under the 5th argument `$parent` (default `0`). |
| `PageField` | select | Pages, as given by `get_pages()` with the 5th argument `$args`, indented by depth. |

```php
<?php

use WonderWp\Component\Form\Field\CategoryField;

$form->addField(new CategoryField('category', null, ['label' => __('Category', 'my-plugin')], [], 0));
```

- The select fields start with an empty option, labelled with the `firstOptionLabel` display rule, or with the field label. `PageField` starts with a `0 => 'Page'` option instead.
- `$parentCategory` defaults to `0` (all top-level categories): pass it explicitly only to start from a different category.
- `CategoryRadioField` and `CategoriesCheckBoxesField` take a 6th argument, `$textDomain`. They label each category with `__('term_<slug>', $textDomain)`, and fall back to the category name when there is no translation. Without a text domain, they use the one returned by the `wwp_forms.translatable_field.default_textdomain` filter (default `'default'`).
- `TranslatedCategoryField` works the same way: it uses `TranslatableFieldTrait`, so its text domain comes from its own `setTextDomain()` or, by default, from the `wwp_forms.translatable_field.default_textdomain` filter, and it falls back to the category name when there is no translation.

## Security considerations

- A submitted value outside the field's own options is rejected by default, before your own validation rules run: see [Validating submitted data](05_Validating_submitted_data.md). Nothing to add for a value you built yourself, a value filled in JavaScript needs `'strictOptions' => false`.
- Option labels passed to `setOptions()` are escaped with `esc_html()` by the view (`SelectField`, `RadioField`, `CheckBoxesField`): a label that comes from a user or from the database is safe to pass as is. A field's own `label`/`help`/`before`/`after` display rules stay trusted HTML, as elsewhere in the package (see [Rendering a form](04_Rendering_a_form.md)).

## See also

- [Choosing a field type](02_Choosing_a_field_type.md) — single-value fields
- [Validating submitted data](05_Validating_submitted_data.md) — rules and errors
- [Reference](90_Reference.md) — public API of the option fields
