# Forms

The `wonderwp/form` package lets you build HTML forms as PHP objects: a form holds fields, a view renders them, a validator checks the submitted data against their rules.
The form, its view and its validator come from the container, ready to use: there is no service to write and nothing to register.

## When to use it

- Your plugin or theme shows a form (contact, registration, search filters) and must validate what is posted.
- You build admin screens: meta boxes, settings pages, read-only summaries.
- To filter a list of posts with a form, see [wonderwp/filter](https://github.com/wonderwp/Filter), which builds its forms with this package.
- To clean request values, use the [Sanitizer](../14_Sanitizer/index.md): validation doesn't sanitize.

## Quick start

`composer require wonderwp/form` (PHP ^8.3, WordPress 7)

In a template, a shortcode or a controller action:

```php
<?php

use Respect\Validation\Validator as v;
use WonderWp\Component\DependencyInjection\Container;
use WonderWp\Component\Form\Field\EmailField;
use WonderWp\Component\Form\Field\InputField;
use WonderWp\Component\Form\Field\NonceField;

$container = Container::getInstance();
$form      = $container['wwp.form.form']->setName('contact-form')
    ->addField(new InputField('fullname', null, ['label' => __('Name', 'my-plugin')], [v::notEmpty()->length(2, 50)]))
    ->addField(new EmailField('email', null, ['label' => __('Email', 'my-plugin')], [v::notEmpty()->email()]))
    ->addField(new NonceField('contact_nonce'));

if (isset($_POST['contact_nonce'])) {
    $errors = $container['wwp.form.validator']->setFormInstance($form)->validate(wp_unslash($_POST), 'my-plugin');
    if (empty($errors)) {
        // Valid: sanitize wp_unslash($_POST), then save it or send it by mail.
    }
}

echo $form->renderView(['formEnd' => ['submitLabel' => __('Send', 'my-plugin')]]);
```

That's all. The view renders the form with a nonce and the `required` attributes; after an invalid submission, it shows each error next to its field.

## Key concepts

- **Form** — an object holding fields, optionally in groups, with their values. → [Building a form](01_Building_a_form.md)
- **Field** — one class per input type, built with a name, a value, display rules and validation rules. → [Choosing a field type](02_Choosing_a_field_type.md) and [Fields with options](03_Fields_with_options.md)
- **View** — turns a form into HTML, from render options and the display rules of each field. It escapes field values, option labels and error messages by default; `label`, `help`, `before`/`after` and similar display rules are trusted HTML. → [Rendering a form](04_Rendering_a_form.md)
- **Validator** — checks submitted data against the [Respect\Validation](https://github.com/Respect/Validation/tree/2.5.0/docs) rules of each field, and stores the errors on the form. → [Validating submitted data](05_Validating_submitted_data.md)

## Configuration

- **Error messages** — pass your text domain to `validate()` to translate them, or change them with the `wwp.formvalidator.exception.triggered` filter. → [Validating submitted data](05_Validating_submitted_data.md)
- **Category labels** — the `wwp_forms.translatable_field.default_textdomain` filter sets the text domain of `CategoryRadioField` and `CategoriesCheckBoxesField`. → [Fields with options](03_Fields_with_options.md)

Full list of container keys, manager service slots and hooks: [Reference](90_Reference.md)

## Going further

- [Building a form](01_Building_a_form.md) — fields, groups, filling and reading values
- [Choosing a field type](02_Choosing_a_field_type.md) — inputs, text areas, checkbox, nonce, honeypot
- [Fields with options](03_Fields_with_options.md) — selects, radios, checkbox groups, categories, pages
- [Rendering a form](04_Rendering_a_form.md) — render options, display rules, read-only and settings views
- [Validating submitted data](05_Validating_submitted_data.md) — rules, errors, messages
- [Overriding the form view](06_Overriding_the_form_view.md) — rarely needed: replace the default view or validator for every form
- [Reference](90_Reference.md) — container keys, hooks, public API
- [Upgrading](99_Upgrading.md) — from Respect\Validation 1.x and the former `Validation\Validator` class

## See also

- [Dependency Injection](../01_Dependency_Injection/index.md) — the container that provides the form, view and validator
- [Sanitizer](../14_Sanitizer/index.md) — cleaning request values
- [wonderwp/filter](https://github.com/wonderwp/Filter) and [wonderwp/panel](https://github.com/wonderwp/Panel) — filter forms and meta boxes built on this package
