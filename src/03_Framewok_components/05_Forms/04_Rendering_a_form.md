# Rendering a form

This page shows how to turn a form into HTML: the render options, the display rules of each field, and the other views shipped with the package.

## Rendering

```php
echo $form->renderView([
    'formStart' => ['action' => esc_url(home_url('/contact/')), 'id' => 'contact-form'],
    'formEnd'   => ['submitLabel' => __('Send', 'my-plugin')],
]);
```

`renderView($opts)` takes a new view from the `wwp.form.view` container key, gives it the form and returns `render($opts)`. `$form->getView()` returns that view if you need to call it yourself.
The default view, `WonderWp\Component\Form\FormView`, renders the `<form>` tag, the ungrouped fields, each group as a `<fieldset>`, then a submit button and the closing tag.

## Render options

| Option | Default | Effect |
|---|---|---|
| `formStart` | `['method' => 'post', 'enctype' => 'multipart/form-data', 'class' => ['wwpform', <form name>]]` | HTML attributes of the `<form>` tag, merged with the defaults. `showFormTag => false` omits the tag. |
| `formBeforeFields` | `[]` | HTML strings rendered before the fields, in a `<div class="form-before-fields">`. |
| `formEnd` | see below | Submit and reset buttons, closing tag. |
| `allowFields` | all | Names of the ungrouped fields to render. |
| `excludeFields` | none | Names of the ungrouped fields not to render. |

`formEnd` accepts `showFormTag` (`true`), `showSubmit` (`true`), `submitLabel` (`__('submit')`), `showReset` (`false`), `resetLabel` (`__('reset')`), and the button attributes `btnAttributes` (`type="submit" class="btn button"`) and `resetbtnAttributes` (`type="reset" class="btn button btn-secondary"`).

To embed the fields in a form you render yourself (a meta box, a settings page), pass `'formStart' => ['showFormTag' => false]` and `'formEnd' => ['showFormTag' => false, 'showSubmit' => false]`.

## Display rules

The third argument of a field sets how it is rendered:

| Rule | Effect |
|---|---|
| `label` | Label text. `false` or absent: no `<label>`. |
| `labelAttributes` | HTML attributes of the `<label>`. `for` defaults to the input id. |
| `labelInverted` | `true` renders the label after the input (default for checkboxes and radios). |
| `inputAttributes` | HTML attributes of the input: `class`, `placeholder`, `multiple`, `data-*`… `name` and `id` default to the field name. |
| `wrapAttributes` | HTML attributes of the wrapping `<div>`. `no-wrap => true` removes the wrapper. |
| `help` | Help text, rendered in a `<div class="help">` after the input. |
| `before-wrap`, `before`, `after`, `after-wrap` | HTML strings rendered before and after the wrapper, and inside it before the label and after the input. |

```php
new \WonderWp\Component\Form\Field\InputField('phone', null, [
    'label'           => __('Phone', 'my-plugin'),
    'help'            => __('We only call during office hours.', 'my-plugin'),
    'inputAttributes' => ['placeholder' => '+33 1 23 45 67 89', 'autocomplete' => 'tel'],
    'wrapAttributes'  => ['class' => ['col-6']],
]);
```

The wrapper always gets the classes `form-group`, `<tag>-wrap` and `<name>-wrap`, and `has-error` when the field has errors. The input gets `form-control` and, for an `<input>`, its type.

## Attributes derived from validation rules

The view reads the validation rules of each field:

- a `notEmpty()` rule adds `required="required"` to the input, and appends `wp_required_field_indicator()` to the label (`<span class="required">*</span>`);
- a `regex()` rule adds a `pattern` attribute, built from the rule's own pattern: `v::regex('/^[0-9]{5}$/')` adds `pattern="^[0-9]{5}$"`. Only a `/…/`-delimited pattern with no modifier produces a `pattern` attribute; a pattern using another delimiter or a modifier (`#…#i`) is still enforced on the server, just not mirrored in HTML.
- a rule wrapped in `v::optional()` or `v::not()` is unwrapped first, so `v::optional(v::regex(...))` still adds `pattern`.

No `maxlength`, `minlength`, `min` or `max` attribute is derived: set them in `inputAttributes` if you want the browser to check them.

## Errors

After [validation](05_Validating_submitted_data.md), each invalid field shows its messages in a `<label class="label-error">`, joined by commas, and its wrapper gets the `has-error` class. The form also gets an empty `<div class="form-errors"></div>` at the top, for your own summary.

## Rendering fields one by one

Each field is rendered only once per form object: a field already rendered outputs nothing. This lets you place some fields yourself, then let `render()` output the others:

```php
$view = $form->getView();
echo $view->formStart();
echo '<div class="row">' . $view->renderField('firstname') . $view->renderField('lastname') . '</div>';
echo $view->render(['formStart' => ['showFormTag' => false]]); // remaining fields, submit, </form>
```

The same rule means that rendering the same form object twice outputs the fields only the first time. Build a new form for each rendering.

## Other views

The container provides two other views. Give them the form with `setFormInstance()`:

- `wwp.form.view.readOnly` (`FormViewReadOnly`) shows each value as text in a `<span class="readOnlyVal">`, the label of the selected option for option fields, and no submit button. Hidden fields show no value. Use it for a summary page.
- `wwp.form.view.wpOptions` (`FormViewWpOptions`) renders each field as a `<tr>` of a WordPress settings table: the label in a `<th>`, the input and its help (as `<p class="description">`) in a `<td>`.

```php
$view = \WonderWp\Component\DependencyInjection\Container::getInstance()['wwp.form.view.wpOptions'];
$view->setFormInstance($form);
echo '<table class="form-table">';
foreach ($form->getFields() as $field) {
    echo $view->renderField($field);
}
echo '</table>';
```

## Security considerations

**The view escapes field values, option labels and error messages by default**, with `esc_attr()`, `esc_html()` or `esc_textarea()` as the markup needs. This is what makes the natural flow safe: validate the submission, `fill()` the form with the submitted data to show it again, and `renderView()` — a value such as `"><script>…` comes back as text, not as HTML.

```php
$errors = $container['wwp.form.validator']->setFormInstance($form)->validate(wp_unslash($_POST));
if (!empty($errors)) {
    $form->fill(wp_unslash($_POST)); // safe to show again: the view escapes it
}
echo $form->renderView();
```

`label`, `help`, `before`, `after`, `before-wrap`, `after-wrap`, `formBeforeFields`, a `FormGroup`'s title and the submit/reset button labels are the exception: they are trusted HTML, never escaped, so you can put a link in a label ("I accept the <a>terms</a>"). Escape them yourself with `esc_html()` before passing them to a field when they come from a database or from a user, rather than from your own code.

Build `formStart.action` with `esc_url()`.

/!\ **Breaking**: a project that already escaped values itself before filling the form (the former, documented workaround) now sees them escaped twice (`&amp;amp;`). Drop that workaround: fill the form with the raw, unslashed data. See [Upgrading](99_Upgrading.md).

## See also

- [Validating submitted data](05_Validating_submitted_data.md) — producing the errors shown by the view
- [Overriding the form view](06_Overriding_the_form_view.md) — rarely needed: change the markup of every form
- [Reference](90_Reference.md) — `FormViewInterface` methods
