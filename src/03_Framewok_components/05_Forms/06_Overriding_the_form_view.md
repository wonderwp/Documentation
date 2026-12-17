# Overriding the form view

This page shows how to replace the default view, or the default validator, for every form of the site. Most projects never need it: [display rules and render options](04_Rendering_a_form.md) cover classes, attributes and wrappers.

## When to override

- Your theme needs a markup the display rules can't produce, for every form: other error markup, other wrappers, a CSS framework.
- You want another validator class for every form.

The default view already escapes field values, option labels and error messages (see [Security considerations](04_Rendering_a_form.md) in Rendering a form); overriding it is not needed just for that.

For a single form, don't override anything: build your view and give it the form, as shown in [Other views](04_Rendering_a_form.md).

## Writing the view

Extend `WonderWp\Component\Form\FormView` and override the methods of `WonderWp\Component\Form\FormViewInterface` you need: `formStart()`, `formErrors()`, `fieldWrapStart()`, `fieldLabel()`, `fieldStart()`, `fieldBetween()`, `fieldEnd()`, `fieldError()`, `fieldHelp()`, `fieldWrapEnd()`, `renderGroup()`, `formEnd()`. Each one receives a field object or a field name.

```php
<?php

namespace MyVendor\Theme\Form;

use WonderWp\Component\Form\FormView;

class ThemeFormView extends FormView
{
    public function fieldError($field)
    {
        if (is_string($field)) {
            $field = $this->getFormInstance()->getField($field);
        }
        if ($field === null || empty($field->getErrors())) {
            return '';
        }

        return '<div class="invalid-feedback">' . esc_html(implode(', ', $field->getErrors())) . '</div>';
    }
}
```

## Replacing the container keys

The package declares its keys when the framework loads, before plugins and themes. Redefine them afterwards, for example in your theme's `functions.php` or in your plugin bootstrap file:

```php
<?php

use MyVendor\Theme\Form\ThemeFormView;
use WonderWp\Component\DependencyInjection\Container;

$container = Container::getInstance();
$container['wwp.form.view'] = $container->factory(function () use ($container) {
    return new ThemeFormView($container['wwp.form.validator']);
});
```

- Keep `factory()`: each form needs its own view, since a view holds one form.
- Pass the validator to the view: it reads the validation rules to add `required` and the label marker. Without it, no attribute is derived.
- `$form->renderView()` and `$form->getView()` now use your view. Views you build yourself, and the `wwp.form.view.readOnly` and `wwp.form.view.wpOptions` keys, are not affected.
- To replace the validator, redefine `wwp.form.validator` with a class implementing `WonderWp\Component\Form\FormValidatorInterface`. It is used by `wwp.form.view`, `wwp.form.view.wpOptions` and `RadioField`.
- Code that runs in a must-use plugin, before the framework loads, must hook on `wonderwp.loader.load` with a priority above 10.

## Security considerations

Your view prints what the fields hold. Escape values with `esc_attr()` in attributes and `esc_textarea()` in text areas, and texts with `esc_html()`, unless your project guarantees they are escaped before they reach the form.

## See also

- [Rendering a form](04_Rendering_a_form.md) — the default markup and its options
- [Dependency Injection](../01_Dependency_Injection/index.md) — how the container works
- [Reference](90_Reference.md) — container keys and `FormViewInterface`
