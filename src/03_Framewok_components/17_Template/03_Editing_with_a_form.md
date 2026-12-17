# Editing with a form

This page shows how the edit view displays a `wonderwp/form` form in your plugin's admin page.

## Prerequisites

A form built with [wonderwp/form](../05_Forms/index.md). The edit view only renders it: building the form, validating the posted data and saving it stay in your controller action.

## Rendering the edit view

```php
public function editAction()
{
    $container = \WonderWp\Component\DependencyInjection\Container::getInstance();
    $form      = $container['wwp.form.form']->setName('book-form')
        ->addField(new \WonderWp\Component\Form\Field\InputField('title', null, ['label' => __('Title', 'library')]))
        ->addField(new \WonderWp\Component\Form\Field\NonceField('book_nonce'));

    // Validate and save here, when the form is posted (see "Security considerations").

    $container['wwp.views.editAdmin']
        ->registerFrags($this->manager->getConfig('prefix'))
        ->render([
            'title'        => get_admin_page_title(),
            'tabs'         => $this->getTabs(),
            'formView'     => $form->getView(),
            'formViewOpts' => ['formEnd' => ['submitLabel' => __('Save', 'library')]],
            'notification' => null,
        ]);
}
```

The list table's "Add New" button links to `action=edit`, so this action is reached from the list without a tab.

## What the edit fragment does

| Variable | Expected value |
|---|---|
| `$formView` | Required. An object implementing `WonderWp\Component\Form\FormViewInterface`, usually `$form->getView()`. Otherwise the fragment throws an `Exception` ("Given Form View object should implement …"). |
| `$formViewOpts` | Optional. The render options passed to `$formView->render()`: `formStart`, `formEnd`… See [Rendering a form](../05_Forms/04_Rendering_a_form.md). |
| `$notification` | Optional. An object printed above the form when set, typically a `WonderWp\Component\Notification\AdminNotification`. Omit it, or pass `null`, when there is nothing to show. |

The output is `<div class="edit-form-wrap">`, the notification, then the form markup returned by `$formView->render($formViewOpts)`.

## Security considerations

- **Nothing in the form is escaped.** The edit fragment prints the markup of `$formView->render()` as is, and the default `wonderwp/form` view escapes neither values nor labels. Follow the contract of [Rendering a form](../05_Forms/04_Rendering_a_form.md): escape labels and help texts you don't control, and never fill the form with raw request data (an edit form filled from the database is the same: escape the stored values for display).
- **The notification is printed raw.** `AdminNotification` inserts its message without escaping: pass `esc_html($message)` when you build it.
- **Saving is yours.** The view does not process the submission. In your action, before rendering: verify the nonce (`wp_verify_nonce()` on the `NonceField` value), check the capability (`current_user_can()`), validate with the form validator, then sanitize before saving.

## See also

- [Forms](../05_Forms/index.md) — building, rendering and validating the form
- [Listing items](02_Listing_items.md) — the list that links to this page
- [Rendering an admin page](01_Rendering_an_admin_page.md) — views, fragments, tabs
