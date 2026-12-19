# Validating submitted data

This page shows how to declare validation rules on fields, check submitted data against them, and read or customize the error messages.

## Declaring rules

The fourth argument of a field is a list of validators from [Respect\Validation](https://github.com/Respect/Validation/tree/2.5.0/docs) 2.x. Build each one with the `v::` facade, and chain rules inside it:

```php
<?php

use Respect\Validation\Validator as v;
use WonderWp\Component\Form\Field\InputField;
use WonderWp\Component\Form\Field\NumericField;

$form->addField(new InputField('fullname', null, ['label' => __('Name', 'my-plugin')], [v::notEmpty()->length(2, 50)]));
$form->addField(new NumericField('age', null, ['label' => __('Age', 'my-plugin')], [v::optional(v::intVal()->between(18, 120))]));
```

- Each item of the list is usually a `v::…` validator, but a bare rule object (`new \Respect\Validation\Rules\NotEmpty()`) works too.
- Each rule of the chain is checked separately, and **each failing rule keeps its own message**: `v::notEmpty()->length(2, 50)` on an empty value reports both `notEmpty` and `length`, not just the last one checked.
- `setValidationRules()` replaces the list of a field; `getValidationRules()` reads it.
- `notEmpty()` rejects `''`, `null`, `[]`, `'0'` and `0`. For a number that may be zero, use `v::notOptional()->intVal()` instead.

## Validating a submission

The validator is a factory under the `wwp.form.validator` container key. Give it the form, then the submitted data:

```php
<?php

use WonderWp\Component\DependencyInjection\Container;

$validator = Container::getInstance()['wwp.form.validator'];
$errors    = $validator->setFormInstance($form)->validate(wp_unslash($_POST), 'my-plugin');

if (empty($errors)) {
    // The data is valid: process it.
}
```

`validate(array $data, string $translationDomain = 'default')` checks every field, grouped ones included.

Before the rules you declared, the validator runs its own structure check on the value:

- a field without options only accepts a scalar: an array submitted for a plain `InputField` is rejected (`This field expects a single value.`), before your own rules even run;
- a field with options (`SelectField`, `RadioField`, `CheckBoxesField`, a category or page field…) only accepts one of its own option keys (`This value is not one of the available choices.`) — the protection described in [Fields with options](03_Fields_with_options.md) is on by default, nothing to add;
- a field whose options are filled in JavaScript, after the form is rendered, needs the display rule `'strictOptions' => false` to accept a choice it didn't start with.

This structure check runs even on an empty value (it lets `v::notEmpty()` reject it as usual), and its own error is keyed `structure` (see **Reading errors** below).

- The lookup uses the field's HTML input name, exactly like `fill()`: a field whose `inputAttributes.name` is `address[city]` is checked against `$data['address']['city']`, not `$data['address_city']`. Pass `validate()` the same data you gave `fill()`.
- A field missing from `$data` is checked against `null`. Wrap the rules of optional fields in `v::optional()`.
- Uploaded files are not in `$_POST`. For a `FileField`, merge them: `validate(array_merge(wp_unslash($_POST), $_FILES))`.
- `EditorField` has no rules: it is not validated by `FormValidator`. Validate `$data['<name>']` yourself and sanitize it with `wp_kses_post()` before saving it, since it holds HTML from the WordPress editor:

```php
$content = wp_kses_post(wp_unslash($_POST['body'] ?? ''));
```

## Reading errors

`validate()` returns an empty array when the data is valid. Otherwise it returns one entry per invalid field, itself keyed by the **name of the rule that failed** (`notEmpty`, `email`, `length`, `structure`…), not by the field's label:

```php
$errors = [
    'fullname' => ['length' => 'Name must have a length between 2 and 50'],
    'email'    => ['email' => 'Email must be valid email'],
];
```

The errors are also stored on the form (`$form->getErrors()`) and on each field (`$field->getErrors()`): render the form again and the view shows them next to the fields (see [Rendering a form](04_Rendering_a_form.md)).

A field keeps **one message per failing rule**: `v::notEmpty()->length(2, 50)` on an empty value reports both `notEmpty` and `length`. A rule wrapped in `v::not()` or `v::optional()` is keyed by the rule it wraps (`v::not(v::notEmpty())`, used by `HoneyPotField`, is keyed `notEmpty`).

/!\ **Breaking**: the inner key used to be the field's label (or its name, with no label); it is now the rule's name. Code that reads an error by that inner key (`$errors['fullname']['Name']`), rather than just displaying every message under the field's own key, must read it by rule name instead. See [Upgrading](99_Upgrading.md).

## Error messages

Messages are the English messages of Respect\Validation. `{{name}}` is replaced by the field `label` (with HTML tags stripped), or by the field name when there is no label. A name already set on the validator with `setName()` is kept, not overwritten; `setTemplate()` works as Respect\Validation documents it.

Two ways to change them:

- **Translate them.** Each final message goes through `__($message, $translationDomain)`, with the domain passed to `validate()`. The strings to translate are whole sentences, such as `Name must not be empty`.
- **Replace them** with the `wwp.formvalidator.exception.triggered` filter. It receives the Respect exception, the form, the field and the submitted value, and must return the exception:

```php
<?php

use Respect\Validation\Exceptions\EmailException;
use Respect\Validation\Exceptions\ValidationException;

add_filter('wwp.formvalidator.exception.triggered', function (ValidationException $exception) {
    if ($exception instanceof EmailException) {
        $exception->updateTemplate(__('Please enter a valid email address.', 'my-plugin'));
    }

    return $exception;
});
```

## Rules shipped with the package

When the framework loads, the package adds its namespace to the default Respect factory, for the whole site. Two rules are declared:

- `v::wpNonce($action)` passes when `wp_verify_nonce($value, $action)` does. `NonceField` adds it for you.
- `v::wpTerm($parentId = null)` checks that the value is a category id, optionally under a given parent.

`FormValidator::hasRule($rules, $ruleName)` and `FormValidator::getRule($rules, $ruleName)` look for a rule in a list of validators, by short (`'NotEmpty'`) or full class name. The view uses them to derive HTML attributes.

## Security considerations

- Validation checks a value; it doesn't make it safe. Sanitize what you store (`sanitize_text_field()`, `sanitize_email()`, `absint()`…) and escape what you print.
- Validate on the server even when the browser checks `required` or `pattern`: anyone can post anything.
- Add a [`NonceField`](02_Choosing_a_field_type.md) to forms that change data, and check `current_user_can()` before acting: the nonce proves the request comes from your form, not that the user may do it.
- For uploads, `v::notEmpty()` only says a file entry exists. Handle the file with `wp_handle_upload()`, which checks its type, and check its size.
- Rendering the form filled with the submitted data is safe by default: the view escapes what it prints. See [Rendering a form](04_Rendering_a_form.md).

## See also

- [Respect\Validation rules](https://github.com/Respect/Validation/blob/2.5.0/docs/08-list-of-rules-by-category.md) — the full list of rules
- [Rendering a form](04_Rendering_a_form.md) — how errors are displayed
- [Reference](90_Reference.md) — the `wwp.formvalidator.exception.triggered` filter and `FormValidatorInterface`
